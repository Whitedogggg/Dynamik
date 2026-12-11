# Trang Lofi — thiết kế

**Yêu cầu (27/11/2026):** "https://www.lofi.cafe/ https://lifeat.io/app?space=685 tôi có 2 trang này để ní tham khảo làm
tính năng phát nhạc lofi ngay trên app, ní tham khảo xong rồi lập plan giúp tôi nhé."
Ní đã chọn: **trang Lofi riêng**, **âm thanh nền kèm trong app**, **Pomodoro tự phát/dừng lofi** (có công tắc).

## Hai trang tham khảo làm gì (đọc ngày 27/11/2026)
- **lofi.cafe:** 10 luồng YouTube live (thư viện `react-player`): Chillhop Radio `5yx6BWlEVcY`, lofi hip hop radio
  `7NOSDKb0HlU`, Coffee Shop Radio `blAFxjhg62k`, ChillSynth FM `UedTcufyrHc`, Space Ambient `BLIKwfIJIyo`…;
  ảnh nền GIF lấy từ `media.lofi.cafe/v1/gifs/`; có chọn kênh, phát/dừng, âm lượng.
- **LifeAt:** cảnh nền động, "nhạc tuyển chọn", widget phát YouTube / Apple Music, thư viện âm thanh nền có
  âm lượng riêng từng tiếng và trộn được nhiều tiếng, kèm Pomodoro, ghi chú, việc cần làm.

## Vì sao không dùng nguồn giống họ
Điều khoản YouTube cấm phát video ở chế độ ẩn hoặc tách riêng phần âm thanh khỏi trình phát. Muốn làm đúng luật
thì phải nhúng hẳn một trình duyệt (WebView2): thêm thư viện mới, tốn khoảng 100 MB RAM. Radio Internet thì sinh
ra để được phát bằng các trình phát như thế này: mỗi đài tự lo bản quyền, và Windows phát được mà không cần thêm thư viện.

## Mục tiêu
- **Trang Lofi** (trang mới số 9, mặc định nằm sau Music): một hàng nút chọn kênh, kênh đang phát kèm nút
  phát/dừng và thanh âm lượng, bộ trộn âm thanh nền, hẹn giờ tắt.
- **Các đài** (19 đài, mình đã thử ngày 27/11/2026: đều phát được khi gửi kèm User-Agent của app). 6 đài **bật sẵn**,
  13 đài còn lại bật được trong Settings › Lofi:

  | Đài | Thể loại | Luồng | Mặc định |
  |---|---|---|---|
  | SomaFM Groove Salad | downtempo, chill | `https://ice2.somafm.com/groovesalad-128-mp3` | bật |
  | SomaFM Fluid | hip hop không lời | `https://ice2.somafm.com/fluid-128-mp3` | bật |
  | laut.fm Lofi | lofi | `https://stream.laut.fm/lofi` | bật |
  | Zeno Lofi | lofi hip hop | `https://stream.zeno.fm/0r0xa792kwzuv` | bật |
  | FluxFM Chillhop | chillhop | `https://streams.fluxfm.de/Chillhop/mp3-128/streams.fluxfm.de/` | bật |
  | Box Lofi | lofi | `https://boxradio-edge-00.streamafrica.net/lofi` | bật |
  | SomaFM Vaporwaves | vaporwave | `https://ice4.somafm.com/vaporwaves-128-mp3` | tắt |
  | SomaFM Beat Blender | deep house, downtempo | `https://ice2.somafm.com/beatblender-128-mp3` | tắt |
  | SomaFM Lush | giọng nữ êm, chillout | `https://ice2.somafm.com/lush-128-mp3` | tắt |
  | SomaFM Bossa Beyond | bossa nova | `https://ice2.somafm.com/bossa-128-mp3` | tắt |
  | SomaFM Sonic Universe | jazz | `https://ice2.somafm.com/sonicuniverse-128-mp3` | tắt |
  | SomaFM Secret Agent | lounge, nhạc phim | `https://ice2.somafm.com/secretagent-128-mp3` | tắt |
  | SomaFM Deep Space One | ambient vũ trụ | `https://ice2.somafm.com/deepspaceone-128-mp3` | tắt |
  | SomaFM Drone Zone | ambient (ngủ, tập trung) | `https://ice2.somafm.com/dronezone-128-mp3` | tắt |
  | SomaFM Space Station Soma | ambient, electronica | `https://ice2.somafm.com/spacestation-128-mp3` | tắt |
  | Radio Record Lofi | lofi | `https://radiorecord.hostingradio.ru/lofi96.aacp` (AAC) | tắt |
  | Radio Record Chill | chillout | `https://radiorecord.hostingradio.ru/chil96.aacp` (AAC) | tắt |
  | Nightride Chillsynth | synthwave chill | `https://stream.nightride.fm/chillsynth.mp3` | tắt |
  | Nightride FM | synthwave | `https://stream.nightride.fm/nightride.mp3` | tắt |

  Đài nào không trả lời thì trang báo ra, và (nếu bật trong Settings) tự chuyển sang đài kế tiếp đang bật.
- **Bộ trộn âm thanh nền** (8 tiếng, đều là bản thu **CC0** trên Freesound; giấy phép đã kiểm tra trên trang từng file):

  | Tiếng | Bản thu | Tác giả, số trên Freesound | Dài gốc |
  |---|---|---|---|
  | 🌧 Mưa | Slowly Raining Loop | unfa, #177479 | 1:13 |
  | ☕ Quán cà phê | Coffee Shop, low chatter, barista | AwenAudio, #403066 | 2:31 |
  | 🔥 Lửa trại | Campfire 01 | HECKFRICKER, #729395 | 1:49 |
  | 🌊 Sóng biển | oceanwaves-10 | Rmutt, #156598 | 2:19 |
  | ⛈ Giông | Thunderstorm with rain (loop) | VKProduktion, #704603 | 2:08 |
  | 🐦 Chim rừng | Alishan forest birds & dawn | BayTsai, #860231 | 0:40 |
  | 🍃 Gió qua cây | Wind through trees (loop) | NomadApe, #444921 | 1:10 |
  | 🦗 Dế đêm | Crickets At Night - Raw | Defelozedd94, #522299 | 3:43 |

  Mỗi tiếng được cắt còn khoảng 60 giây, mono 64 kbps (riêng chim rừng giữ 40 giây), nối đầu–cuối bằng 2 giây làm mờ
  chồng nhau để phát lặp không nghe chỗ nối; tổng khoảng 4 MB trong exe. Mỗi tiếng có âm lượng riêng (0 = tắt),
  nghe riêng hoặc trộn cùng đài. CC0 không bắt buộc ghi công, nhưng README và Settings › Lofi vẫn ghi tên tác giả.
- **Hẹn giờ tắt:** tắt / 15 / 30 / 60 / 90 phút; hết giờ thì nhạc và âm thanh nền nhỏ dần trong 10 giây rồi dừng.
- **Nối với Pomodoro** (Settings › Lofi, mặc định tắt): bắt đầu giờ tập trung thì phát kênh và âm thanh nền dùng
  lần trước; tới giờ nghỉ thì dừng. Nếu ní đang nghe nhạc ở app khác thì không làm gì.
- **Trình điều khiển nhạc của Windows:** hiện trong bảng điều khiển nhạc của Windows và trang Music của notch là
  "Groove Salad · SomaFM", có nút phát/dừng; nút tới/lùi dùng để đổi kênh.
- **Settings › Lofi** (mục mới ở cột trái, icon tai nghe màu tím hồng):
  - **Kênh:** kênh mặc định; bật/tắt từng đài (đài tắt không hiện trên trang Lofi, luôn giữ ít nhất 1 đài);
    tự chuyển sang đài kế tiếp khi đài đang phát mất kết nối (mặc định bật).
  - **Âm lượng:** âm lượng nhạc và từng tiếng nền (Mưa, Quán cà phê, Lửa, Sóng), giống thanh trên trang Lofi;
    nhớ lại mức dùng lần trước.
  - **Hẹn giờ:** thời gian hẹn giờ mặc định (tắt / 15 / 30 / 60 / 90 phút); thời gian nhỏ dần khi dừng (5 / 10 / 30 giây).
  - **Pomodoro:** "Phát lofi khi tập trung" (mặc định tắt); "Dừng khi nghỉ" (mặc định bật); "Phát kèm âm thanh nền"
    (mặc định bật).
  - **Khi mở app:** tiếp tục phát kênh đang nghe lần trước (mặc định tắt, vì app không tự phát tiếng khi chưa được bảo).
  - **Pop-up:** hiện pop-up "Đang phát" khi đổi kênh (dùng chung công tắc "Đang phát" ở mục Cửa sổ bật lên).
  - **Nguồn:** danh sách đài kèm trang web của từng đài; ghi công các file âm thanh nền CC0.
  - Mọi thay đổi lưu ngay như các mục Settings khác; nút "Khôi phục mặc định" ở mục Dữ liệu cũng đặt lại mục này.
- Mọi câu chữ mới có đủ 4 thứ tiếng; trang này ẩn được như các trang khác.

## Không làm
Phát YouTube / Spotify / Apple Music, tên bài đang phát trên đài (siêu dữ liệu ICY), ảnh nền hay GIF động,
cho người dùng tự thêm đài, nhạc nghe khi không có mạng.

## Tuyệt đối tránh
- Nhạc tự phát khi ní chưa bật công tắc Pomodoro.
- Dùng mạng khi không mở trang Lofi (chỉ kết nối khi một kênh đang được phát).
- Một luồng bị treo làm đơ cả notch (việc phát nằm ngoài luồng giao diện; trình phát của Windows chạy bất đồng bộ).

## Các quyết định (mình tự chọn, ní xem có muốn đổi không)
1. Dùng `Windows.Media.Playback.MediaPlayer` của Windows (bật feature `Media_Playback`, `Media_Core` của crate
   `windows`; không thêm crate mới). Một trình phát cho kênh nhạc, mỗi tiếng nền một trình phát riêng ở chế độ lặp.
2. File âm thanh nền nhúng vào exe bằng `include_bytes!` và phát thẳng từ bộ nhớ (`InMemoryRandomAccessStream`),
   nên dùng được khi mất mạng và không để lại file nào trên máy.
3. Danh sách kênh cố định trong code (`LOFI_STATIONS`); cài đặt lưu kênh theo vị trí trong danh sách.
4. Trang số 9: ai chưa sắp xếp lại các trang thì Lofi nằm ngay sau Music; ai đã sắp xếp thì Lofi được thêm vào
   cuối, giống cách đã làm với trang Note.
5. Bảng quyền riêng tư trong README có thêm dòng "Radio lofi → máy chủ của đài: chỉ yêu cầu lấy luồng, khi đang phát".

## Các hướng đã cân nhắc
- **Radio Internet qua trình phát của Windows (đã chọn):** chạy native, nhẹ, hợp lệ, tự hiện trong trình điều khiển nhạc.
- YouTube trong WebView2 nhúng: dùng được đúng các kênh của lofi.cafe, nhưng thêm thư viện nặng và phải tuân luật
  luôn hiện trình phát.
- Mở kênh YouTube trong trình duyệt: làm rất nhanh, nhưng không phải "phát ngay trên app".
