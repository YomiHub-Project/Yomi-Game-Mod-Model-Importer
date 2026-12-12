<p align="center">
  <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode"><img width=120px height=120px src="https://raw.githubusercontent.com/YomiHub-Project/Yomi-Logo/main/Yomi-Game%20Mode.png" alt="Yomi-Game Mod Launcher"></a>
</p>

<h3 align="center">Yomi-Game-Mod-Model-Importer</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Catalog](https://img.shields.io/badge/catalog-schema%201-blue.svg)](importers.json)
[![Launcher](https://img.shields.io/badge/launcher-%E2%89%A5%200.0.8-orange.svg)](https://github.com/YomiHub-Project/Yomi-Game-Mode/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

</div>

---

<p align="center"> Danh mục và cài đặt <b>Model Importer</b> (3Dmigoto) cho <a href="https://github.com/YomiHub-Project/Yomi-Game-Mode">Yomi-Game Mod Launcher</a>.
    <br> Model Importer catalog and settings for Yomi-Game Mod Launcher.
</p>

## 📝 Mục lục / Table of Contents
- [Giới thiệu / About](#about)
- [Bắt đầu / Getting Started](#getting_started)
- [Kiểm thử / Running the tests](#tests)
- [Sử dụng / Usage](#usage)
- [Phát hành / Deployment](#deployment)
- [Xây dựng bằng / Built Using](#built_using)
- [Đóng góp / Contributing](#contributing)
- [Tác giả / Authors](#authors)
- [Ghi nhận / Acknowledgements](#acknowledgement)

## 🧐 Giới thiệu / About <a name = "about"></a>
Kho này chứa **toàn bộ cài đặt Model Importer** mà launcher dùng (sheet Update, dòng 32; liên kết website: [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/)): nguồn phát hành, tên gói, cách nạp mod, tệp
phiên bản, tệp bắt buộc khi kiểm tra toàn vẹn, các khoá `d3dx.ini` launcher ghi, cùng tác giả và giấy phép của từng importer.
Launcher **0.0.8** đọc `importers.json` từ kho này (lưu cache, có bản dự phòng trong exe nên vẫn chạy khi ngoại tuyến).

> Kho **không** phát hành lại tệp nhị phân của tác giả gốc: gói importer luôn được tải từ GitHub Releases của chính tác giả.
> This repo does **not** re-host upstream binaries; packages are always downloaded from the authors' own GitHub Releases.

| ID | Game | Gói phát hành / Release | Tên tệp | XXMI Libs | Nạp mod | Tác giả | Giấy phép |
|---|---|---|---|---|---|---|---|
| `GIMI` | Genshin Impact | [SilentNightSound/GIMI-Package](https://github.com/SilentNightSound/GIMI-Package/releases) | `GIMI-PACKAGE*` | có | hook | SilentNightSound, leotorrez, SpectrumQT | GPL-3.0 |
| `HIMI` | Honkai Impact 3rd | [leotorrez/HIMI-Package](https://github.com/leotorrez/HIMI-Package/releases) | `HIMI-PACKAGE*` | có | hook | SilentNightSound, leotorrez | GPL-3.0 (HI-Model-Importer); HIMI-Package: không có LICENSE |
| `SRMI` | Honkai: Star Rail | [SpectrumQT/SRMI-Package](https://github.com/SpectrumQT/SRMI-Package/releases) | `SRMI*` | có | hook | SilentNightSound, SpectrumQT | GPL-3.0 (SRMI-Package); SR-Model-Importer: không có LICENSE |
| `WWMI` | Wuthering Waves | [SpectrumQT/WWMI-Package](https://github.com/SpectrumQT/WWMI-Package/releases) | `WWMI-PACKAGE*` | có | direct | SpectrumQT | GPL-3.0 |
| `ZZMI` | Zenless Zone Zero | [leotorrez/ZZMI-Package](https://github.com/leotorrez/ZZMI-Package/releases) | `ZZMI-PACKAGE*` | có | hook | leotorrez | GPL-3.0 |
| `EFMI` | Arknights: Endfield | [SpectrumQT/EFMI-Package](https://github.com/SpectrumQT/EFMI-Package/releases) | `EFMI-PACKAGE*` | có | direct | SpectrumQT | GPL-3.0 |
| `3DMIGOTO` | Tower of Fantasy | [bo3b/3Dmigoto](https://github.com/bo3b/3Dmigoto/releases) | `3Dmigoto-*` | không | cbt | bo3b, DarkStarSword, Chiri | GPL-3.0 |

Thư viện dùng chung: [SpectrumQT/XXMI-Libs-Package](https://github.com/SpectrumQT/XXMI-Libs-Package) (`3dmloader.dll`, `d3d11.dll`, `d3dcompiler_47.dll`, GPL-3.0, dựa trên 3Dmigoto của bo3b).

## 🏁 Bắt đầu / Getting Started <a name = "getting_started"></a>
### Cấu trúc / Layout
```
importers.json     danh mục (schema 1) — launcher đọc tệp này
d3dx/<ID>.ini      các khoá launcher ghi vào d3dx.ini ([Loader] target/loader) + ghi chú
CREDITS.md         tác giả & giấy phép các dự án liên quan (sinh từ Yomi-Game-Mode/docs/credits.json)
```
### Trường của mỗi importer / Fields
`id`, `name`, `games` (mã extension), `package.owner/repo/asset`, `xxmiLibs`, `inject` (`hook`|`direct`|`cbt`), `version.file/key`,
`requiredFiles`, `author`, `license`, `homepage`, `sources`, `d3dxDefaults` (`"Section.key": "value"`, chỉ thêm khi khoá chưa có).

## 🔧 Kiểm thử / Running the tests <a name = "tests"></a>
`YomiGameModLauncher.exe --selftest --exit` kiểm tra: danh mục dự phòng đủ 7 importer, mỗi mục có gói + tác giả + giấy phép, từ chối
schema lạ / id sai / đường dẫn `..`, `d3dxDefaults` không ghi đè khoá có sẵn, chọn nguồn theo cài đặt.

## 🎈 Sử dụng / Usage <a name="usage"></a>
Trong launcher: **Cài đặt → Model Importer**
- *Nguồn importer*: **Danh mục Yomi** (khuyến nghị, kho này) hoặc **Repo gốc của tác giả** (giá trị trong `extension.json`).
- *Kiểm tra cập nhật importer khi khởi động*, *Tự cài cập nhật importer* (bỏ qua khi game đang chạy).
- *Cập nhật danh mục importer*, bảng 7 importer: bản đã cài / bản mới nhất / tác giả / giấy phép.
- Trang game: **Cài/Cập nhật Model Importer**, **Mở thư mục Importer**, **Kiểm tra toàn vẹn** (dùng `requiredFiles`).

## 🚀 Phát hành / Deployment <a name = "deployment"></a>
Sửa `importers.json` → tăng `updated` → commit lên `main`. Launcher nhận ở lần khởi động sau (hoặc nút *Cập nhật danh mục importer*).
URL: `https://raw.githubusercontent.com/YomiHub-Project/Yomi-Game-Mod-Model-Importer/main/importers.json`

## ⛏️ Xây dựng bằng / Built Using <a name = "built_using"></a>
- JSON + INI; trình đọc trong launcher: C++17 / Win32 (`src/importers.cpp` của Yomi-Game-Mode).

## ✍️ Đóng góp / Contributing <a name = "contributing"></a>
Khi tác giả importer đổi tên gói hoặc repo, mở PR sửa `importers.json` (giữ đúng tác giả và giấy phép).

## ✍️ Tác giả / Authors <a name = "authors"></a>
- [YomiHub-Project](https://github.com/YomiHub-Project) — Publisher: **Yomi-Project** (danh mục, cài đặt, mã đọc danh mục).
- Tác giả các importer: **SilentNightSound** (GIMI, HIMI, SRMI), **leotorrez** (GIMI, HIMI-Package, ZZMI), **SpectrumQT** (SRMI/WWMI/EFMI-Package, XXMI Libs, XXMI Launcher),
  **bo3b**, DarkStarSword, Chiri (3Dmigoto). Xem bảng đầy đủ trong [CREDITS.md](CREDITS.md).

## 🎉 Ghi nhận / Acknowledgements <a name = "acknowledgement"></a>
- [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode) · [Yomi-Website / game-mod](https://yomihub-project.github.io/Yomi-Website/game-mod/) · [Hướng dẫn / Guide](https://yomihub-project.github.io/Yomi-Website/game-mod/guide.html).
- SpectrumQT/XXMI-Launcher & XXMI-Installer (cách nạp mod, tên gói), TwintailTeam/TwintailLauncher (dữ liệu game), StarBobis/MIMITools.
- Tên, logo và nhãn hiệu game thuộc về chủ sở hữu tương ứng; dự án không liên kết với nhà phát hành.

## Giấy phép / License
GPL-3.0 — xem [LICENSE](LICENSE). Mỗi gói importer giữ giấy phép của tác giả gốc (bảng trên).
