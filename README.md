**Discord:** https://discord.gg/5xEezr7ku | **Destek / Support:** [Ko-fi](https://ko-fi.com/volkytolky) · [Buy Me a Coffee](https://buymeacoffee.com/volkybaba) · [Patreon](https://patreon.com/volkytolky) · [YouTube](https://youtube.com/@Volkybaba)

![Screenshot](screenshot.png)

## Türkçe

### Notlar

Bu portun üzerine kurulduğu, Star Wars: X-Wing Alliance oyununun açık kaynak yeniden uygulaması OpenXWA ve kullandığı aeron çatısı için [elyosh](https://github.com/elyosh)'a teşekkürler.

Bu port, X-Wing Alliance'ı (1999) İngilizce olarak aarch64 üzerinde yerel olarak çalıştırır, SDL3 GPU uyumluluk shim'i üzerinden OpenGL ES ile çizer. Oyun verisi dahil DEĞİLDİR — yasal olarak sahip olduğunuz kopyayı kendiniz sağlamalısınız (kurulum talimatları için port.json'a bakın).

Başlatıcı, ilk çalıştırmada VolkyTolky pilotunu oluşturur (klavye gerekmez) ve Fn düğmesinin ekran görüntüsü alması için kumanda yapılandırmasını hazırlar.

El konsolunda oynamak için eklenen özellikler:
- Fn (guide) düğmesi ekran görüntüsü alır (conf/TotallyOpen/OpenXWA/ içinde frontscreen / moviescreen / flightscreen BMP'leri)
- Select uçuş içi ayarlar menüsünü açar (Abort Mission)
- Sol analog çubuk menülerde, hangarda ve odalarda fare imlecini hareket ettirir
- A tıklar, B Space, X Tab, Y Shift+D (kargo kenetlenmesi)
- R1 hızlandırır, R2 yavaşlatır
- Concourse film kapısı (sağ alt) Cutscene Viewer'ı açar (hikâye filmleri); Back doğrudan hangara döner

### Kontroller

| Düğme | Eylem |
|--|--|
| Left analog | Fare imleci (menüler / hangar / odalar) |
| A | Sol tık |
| B | Space |
| X | Tab |
| Y | D + Shift (kargo kenetlenmesi) |
| Start | Enter |
| Select | Uçuşta ayarlar menüsü (Abort Mission) |
| R1 | ] (hızlandır) |
| R2 | - (yavaşlat) |
| Fn (guide) | Ekran görüntüsü |

### Derleme

Oyun, OpenXWA kaynağından (elyosh) Volkyxwall yamalarıyla (sürüm 1.0.5) derlenir. SDL3, SDL GPU-to-OpenGL ES uyumluluk shim'i tarafından sağlanır, bu yüzden port Vulkan yerine OpenGL ES ile çizer.

## English

## Notes

Thanks to [elyosh](https://github.com/elyosh) for OpenXWA, the open-source
reimplementation of Star Wars: X-Wing Alliance that this port is built
on, and for the aeron framework it uses.

This port runs X-Wing Alliance (1999) in English, natively on aarch64,
rendering through OpenGL ES via the SDL3 GPU compatibility shim. Game
data is NOT included — you must provide your own
legally owned copy (see the install instructions in port.json).

The launcher creates the VolkyTolky pilot on first run (no keyboard
needed) and seeds the controller config so the Fn button takes
screenshots.

Features added for handheld play:
- Fn (guide) button takes screenshots (frontscreen / moviescreen /
  flightscreen BMPs in conf/TotallyOpen/OpenXWA/)
- Select opens the in-flight settings menu (Abort Mission)
- Left analog stick moves the mouse cursor in menus, hangar and rooms
- A clicks, B is Space, X is Tab, Y is Shift+D (cargo docking)
- R1 speeds up, R2 slows down
- Concourse film door (bottom-right) opens the Cutscene Viewer (story films); Back returns straight to the hangar

## Controls

| Button | Action |
|--|--|
| Left analog | Mouse cursor (menus / hangar / rooms) |
| A | Left click |
| B | Space |
| X | Tab |
| Y | D + Shift (cargo docking) |
| Start | Enter |
| Select | Settings menu in flight (Abort Mission) |
| R1 | ] (speed up) |
| R2 | - (slow down) |
| Fn (guide) | Screenshot |

## Compile

The game is built from the OpenXWA source (elyosh) with the Volkyxwall
patches (version 1.0.5). SDL3 is provided by the SDL GPU-to-OpenGL ES
compatibility shim, so the port renders through OpenGL ES, not Vulkan.

## Español

### Notas

Gracias a [elyosh](https://github.com/elyosh) por OpenXWA, la reimplementación de código abierto de Star Wars: X-Wing Alliance en la que se basa este port, y por el framework aeron que utiliza.

Este port ejecuta X-Wing Alliance (1999) en inglés, de forma nativa en aarch64, renderizando mediante OpenGL ES a través del shim de compatibilidad GPU de SDL3. Los datos del juego NO están incluidos: debes proporcionar tu propia copia legal (consulta las instrucciones de instalación en port.json).

El lanzador crea el piloto VolkyTolky en el primer inicio (sin necesidad de teclado) y prepara la configuración del mando para que el botón Fn tome capturas.

Características añadidas para jugar en portátil:
- El botón Fn (guide) toma capturas (BMP frontscreen / moviescreen / flightscreen en conf/TotallyOpen/OpenXWA/)
- Select abre el menú de ajustes en vuelo (Abort Mission)
- El stick analógico izquierdo mueve el cursor del ratón en menús, hangar y salas
- A hace clic, B es Space, X es Tab, Y es Shift+D (acoplamiento de carga)
- R1 acelera, R2 reduce la velocidad
- La puerta de películas del Concourse (abajo a la derecha) abre el Cutscene Viewer (películas de la historia); Back vuelve directamente al hangar

### Controles

| Botón | Acción |
|--|--|
| Left analog | Cursor del ratón (menús / hangar / salas) |
| A | Clic izquierdo |
| B | Space |
| X | Tab |
| Y | D + Shift (acoplamiento de carga) |
| Start | Enter |
| Select | Menú de ajustes en vuelo (Abort Mission) |
| R1 | ] (acelerar) |
| R2 | - (reducir velocidad) |
| Fn (guide) | Captura de pantalla |

### Compilación

El juego se compila desde el código fuente de OpenXWA (elyosh) con los parches de Volkyxwall (versión 1.0.5). SDL3 lo proporciona el shim de compatibilidad SDL GPU-to-OpenGL ES, así que el port renderiza mediante OpenGL ES, no Vulkan.

## Português (BR)

### Notas

Obrigado a [elyosh](https://github.com/elyosh) por OpenXWA, a reimplementação de código aberto de Star Wars: X-Wing Alliance na qual este port se baseia, e pelo framework aeron que ele usa.

Este port executa X-Wing Alliance (1999) em inglês, nativamente em aarch64, renderizando por OpenGL ES através do shim de compatibilidade GPU do SDL3. Os dados do jogo NÃO estão incluídos — você deve fornecer sua própria cópia legal (veja as instruções de instalação em port.json).

O lançador cria o piloto VolkyTolky na primeira execução (sem precisar de teclado) e prepara a configuração do controle para o botão Fn tirar capturas.

Recursos adicionados para jogar no portátil:
- O botão Fn (guide) tira capturas (BMPs frontscreen / moviescreen / flightscreen em conf/TotallyOpen/OpenXWA/)
- Select abre o menu de configurações em voo (Abort Mission)
- O analógico esquerdo move o cursor do mouse em menus, hangar e salas
- A clica, B é Space, X é Tab, Y é Shift+D (acoplamento de carga)
- R1 acelera, R2 reduz a velocidade
- A porta de filmes do Concourse (canto inferior direito) abre o Cutscene Viewer (filmes da história); Back volta direto ao hangar

### Controles

| Botão | Ação |
|--|--|
| Left analog | Cursor do mouse (menus / hangar / salas) |
| A | Clique esquerdo |
| B | Space |
| X | Tab |
| Y | D + Shift (acoplamento de carga) |
| Start | Enter |
| Select | Menu de configurações em voo (Abort Mission) |
| R1 | ] (acelerar) |
| R2 | - (reduzir velocidade) |
| Fn (guide) | Captura de tela |

### Compilação

O jogo é compilado a partir do código-fonte do OpenXWA (elyosh) com os patches do Volkyxwall (versão 1.0.5). O SDL3 é fornecido pelo shim de compatibilidade SDL GPU-to-OpenGL ES, então o port renderiza por OpenGL ES, não Vulkan.

## 中文

### 说明

感谢 [elyosh](https://github.com/elyosh) 提供 OpenXWA——本移植所基于的 Star Wars: X-Wing Alliance 开源重新实现——以及它使用的 aeron 框架。

本移植在 aarch64 上原生运行英文版 X-Wing Alliance (1999)，通过 SDL3 GPU 兼容 shim 以 OpenGL ES 渲染。游戏数据不包含在内——你必须提供自己合法拥有的副本（安装说明见 port.json）。

启动器在首次运行时创建 VolkyTolky 飞行员（无需键盘），并预置控制器配置，使 Fn 按钮可截图。

为掌机游玩添加的功能：
- Fn (guide) 按钮可截图（conf/TotallyOpen/OpenXWA/ 中的 frontscreen / moviescreen / flightscreen BMP）
- Select 打开飞行中设置菜单（Abort Mission）
- 左模拟摇杆在菜单、机库和房间中移动鼠标光标
- A 点击，B 为 Space，X 为 Tab，Y 为 Shift+D（货物对接）
- R1 加速，R2 减速
- Concourse 电影门（右下）打开 Cutscene Viewer（剧情影片）；Back 直接返回机库

### 操作

| 按钮 | 动作 |
|--|--|
| Left analog | 鼠标光标（菜单 / 机库 / 房间） |
| A | 左键点击 |
| B | Space |
| X | Tab |
| Y | D + Shift（货物对接） |
| Start | Enter |
| Select | 飞行中设置菜单（Abort Mission） |
| R1 | ]（加速） |
| R2 | -（减速） |
| Fn (guide) | 截图 |

### 编译

游戏由 OpenXWA 源码（elyosh）加上 Volkyxwall 补丁（版本 1.0.5）构建。SDL3 由 SDL GPU-to-OpenGL ES 兼容 shim 提供，因此本移植通过 OpenGL ES 而非 Vulkan 渲染。

## 日本語

### ノート

このポートの基盤である Star Wars: X-Wing Alliance のオープンソース再実装 OpenXWA と、それが使用する aeron フレームワークについて [elyosh](https://github.com/elyosh) に感謝します。

このポートは X-Wing Alliance (1999) を英語で aarch64 ネイティブ実行し、SDL3 GPU 互換シム経由で OpenGL ES により描画します。ゲームデータは含まれていません — 合法的に所有するコピーを自分で用意してください（インストール手順は port.json を参照）。

ランチャーは初回起動時に VolkyTolky パイロットを作成し（キーボード不要）、Fn ボタンでスクリーンショットを撮れるようコントローラー設定を用意します。

携帯機でのプレイ用に追加された機能：
- Fn (guide) ボタンでスクリーンショットを撮ります（conf/TotallyOpen/OpenXWA/ 内の frontscreen / moviescreen / flightscreen BMP）
- Select で飛行中の設定メニュー（Abort Mission）を開きます
- 左アナログスティックでメニュー、格納庫、部屋のマウスカーソルを動かします
- A はクリック、B は Space、X は Tab、Y は Shift+D（貨物ドッキング）
- R1 で加速、R2 で減速します
- Concourse の映画ドア（右下）で Cutscene Viewer（ストーリームービー）を開きます。Back で格納庫に直接戻ります

### 操作

| ボタン | アクション |
|--|--|
| Left analog | マウスカーソル（メニュー / 格納庫 / 部屋） |
| A | 左クリック |
| B | Space |
| X | Tab |
| Y | D + Shift（貨物ドッキング） |
| Start | Enter |
| Select | 飛行中の設定メニュー（Abort Mission） |
| R1 | ]（加速） |
| R2 | -（減速） |
| Fn (guide) | スクリーンショット |

### コンパイル

ゲームは OpenXWA ソース（elyosh）に Volkyxwall パッチ（バージョン 1.0.5）を適用してビルドされます。SDL3 は SDL GPU-to-OpenGL ES 互換シムにより提供されるため、このポートは Vulkan ではなく OpenGL ES で描画します。

## 한국어

### 참고 사항

이 포트의 기반인 Star Wars: X-Wing Alliance의 오픈 소스 재구현 OpenXWA과 그것이 사용하는 aeron 프레임워크에 대해 [elyosh](https://github.com/elyosh)에게 감사드립니다.

이 포트는 X-Wing Alliance (1999)를 영어로 aarch64에서 네이티브로 실행하며, SDL3 GPU 호환 shim을 통해 OpenGL ES로 렌더링합니다. 게임 데이터는 포함되어 있지 않습니다 — 합법적으로 소유한 복사본을 직접 제공해야 합니다(설치 안내는 port.json 참조).

런처는 첫 실행 시 VolkyTolky 파일럿을 만들고(키보드 불필요) Fn 버튼으로 스크린샷을 찍을 수 있도록 컨트롤러 설정을 준비합니다.

휴대용 플레이를 위해 추가된 기능:
- Fn (guide) 버튼으로 스크린샷을 찍습니다(conf/TotallyOpen/OpenXWA/ 안의 frontscreen / moviescreen / flightscreen BMP)
- Select는 비행 중 설정 메뉴(Abort Mission)를 엽니다
- 왼쪽 아날로그 스틱으로 메뉴, 격납고, 방에서 마우스 커서를 움직입니다
- A는 클릭, B는 Space, X는 Tab, Y는 Shift+D(화물 도킹)
- R1은 가속, R2는 감속합니다
- Concourse 영화 문(오른쪽 아래)은 Cutscene Viewer(스토리 영상)를 엽니다. Back은 격납고로 바로 돌아갑니다

### 조작

| 버튼 | 동작 |
|--|--|
| Left analog | 마우스 커서(메뉴 / 격납고 / 방) |
| A | 왼쪽 클릭 |
| B | Space |
| X | Tab |
| Y | D + Shift(화물 도킹) |
| Start | Enter |
| Select | 비행 중 설정 메뉴(Abort Mission) |
| R1 | ] (가속) |
| R2 | - (감속) |
| Fn (guide) | 스크린샷 |

### 컴파일

게임은 OpenXWA 소스(elyosh)에 Volkyxwall 패치(버전 1.0.5)를 적용해 빌드됩니다. SDL3는 SDL GPU-to-OpenGL ES 호환 shim이 제공하므로 이 포트는 Vulkan이 아닌 OpenGL ES로 렌더링합니다.
