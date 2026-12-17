# claude-code-config

Cấu hình Claude Code dùng chung cho các máy của mình: `settings.json`, prompt hệ thống riêng, phím tắt, theme, hook.
Mỗi máy chạy `claude-sync` 5 phút một lần để lấy commit mới trên `main` và triển khai ra `~/.claude`.

## Cài lên máy mới

Cần `git`, `python3`, và quyền đọc ghi repo này qua `gh auth login` rồi `gh auth setup-git`.

```sh
git clone https://github.com/hotamago/claude-code-config.git ~/.local/share/claude-sync/repo
~/.local/share/claude-sync/repo/bin/claude-sync install --device <tên-máy>
```

Clone qua HTTPS vì có mạng chặn cổng SSH 22. Mạng mở cổng 22 thì dùng `git@github.com:hotamago/claude-code-config.git` cũng được.

Lệnh `install` làm bốn việc:

- tạo lệnh `claude-sync` và `claude-prompt-diff` trong `~/.local/bin`;
- thêm alias `claude` dùng `--system-prompt-file` vào `~/.zshrc` (shell zsh) hoặc `~/.bashrc`, nếu chưa có alias `claude` khác;
- triển khai cấu hình từ repo, file cũ khác nội dung được lưu ở `~/.claude/backups/claude-sync/<giờ>/`;
- bật timer systemd user `claude-sync.timer` (không có systemd thì dùng crontab).

### Windows

Cần Git for Windows, Python 3 và `gh`. Windows và WSL là hai máy riêng: cài ở cả hai, đặt tên `--device` khác nhau.

```powershell
git clone https://github.com/hotamago/claude-code-config.git "$HOME\.local\share\claude-sync\repo"
python "$HOME\.local\share\claude-sync\repo\bin\claude-sync" install --device <tên-máy>
```

Khác với Linux:

- lệnh là file `.cmd` trong `~\.local\bin`, thư mục này phải có trong `PATH`;
- lịch chạy là tác vụ `claude-sync` trong Task Scheduler;
- `install` không sửa `$PROFILE`. Tự thêm hàm `claude` gọi `claude.exe --system-prompt-file "$HOME\.claude\system-prompt.md"`;
- không có thông báo desktop, lỗi chỉ nằm trong log và `claude-sync status`;
- Orca trên Windows dùng hook riêng. Trước khi cài, đặt `hooks` và `statusLine` vào `settings.overlay.json`,
  rồi thêm dòng `orca-agent-hook\.exe` vào `block-patterns` để hook đó không lọt lên repo.

### Máy đã có sẵn cấu hình

`install` ghi đè bằng bản trong repo. Mục nào muốn giữ riêng cho máy thì đặt vào `settings.overlay.json` trước khi cài.

## Dùng hằng ngày

| Lệnh | Việc |
|---|---|
| `claude-sync pull` | Lượt timer: lưu thay đổi cục bộ thành commit, gộp `main` mới, triển khai |
| `claude-sync push` | Như `pull` rồi đẩy lên GitHub. Chạy sau khi sửa cấu hình ở một máy |
| `claude-sync status` | Commit hiện tại, số commit chưa đẩy / chưa gộp, file nào đã sửa cục bộ |
| `claude-prompt-diff` | So prompt riêng với mảnh prompt gốc của bản Claude Code mới nhất |

Thay đổi ở một máy không tự lên GitHub: timer chỉ commit ở máy đó, chạy `claude-sync push` để đẩy.
Hai máy cùng sửa một chỗ thì `pull` báo xung đột và không triển khai gì cho tới khi gộp tay trong repo.

Log ở `~/.local/state/claude-sync/sync.log`. Có `notify-send` thì lỗi và nhắc việc hiện lên desktop, mỗi nội dung tối đa 6 giờ một lần.

## Phần riêng của từng máy

Đặt ở `~/.config/claude-sync/`, không đồng bộ:

- `settings.overlay.json`: khoá JSON riêng của máy. Khi triển khai, overlay được trộn đè lên `settings.json`.
  Khi lưu lên repo, các khoá đó được gỡ ra. Sửa thẳng khoá đó trong `~/.claude/settings.json` thì overlay tự cập nhật theo.
- `block-patterns`: mỗi dòng một biểu thức chính quy. File khớp mẫu thì không được lưu lên repo, và `push` từ chối nếu repo có chuỗi khớp.
  Script luôn chặn thêm các dạng token phổ biến (GitHub, GitLab, AWS, khoá riêng).
- `device`: tên máy ghi trong commit.

Đường dẫn home được lưu là `__HOME__` và thay lại khi triển khai, nên máy có tên người dùng khác vẫn dùng được.

## Khi Claude Code lên bản mới

Sau mỗi lượt đồng bộ, `claude-sync` kiểm `claude --version`. Gặp bản mới, nó chạy `claude-prompt-diff` một lần
và ghi báo cáo vào `~/.local/state/claude-sync/prompt-diff-<bản>.txt`.

Báo cáo lấy mảnh gốc từ repo [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts)
và gồm ba phần:

1. mảnh trong `prompt-map.conf` đã đổi từ mốc duyệt, kèm diff;
2. các dòng về System Prompt trong CHANGELOG từ mốc duyệt;
3. câu nào của mảnh gốc không còn trong `~/.claude/system-prompt.md`.

Sửa prompt xong thì chạy `claude-prompt-diff --ack` để lấy bản hiện tại làm mốc duyệt.
Chép thêm mảnh nào vào prompt thì thêm tên file của mảnh đó vào `prompt-map.conf`.

## Lưu ý

- Repo để private và không chứa dữ liệu công ty. Phần như vậy để trong overlay của máy đó.
- `settings.json` có hook, mà hook là lệnh tự chạy. Ai đẩy được lên repo này thì chạy được lệnh trên mọi máy đã cài.
- Tắt đồng bộ ở một máy: `systemctl --user disable --now claude-sync.timer`. Trên Windows: `Disable-ScheduledTask claude-sync`.
