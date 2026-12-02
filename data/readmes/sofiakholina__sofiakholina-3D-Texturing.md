# sofiakholina-3D-Texturing

**Русский** · [English](#english)

**Текстурирование своей 3D-модели по фото в ComfyUI: 4 workflow + установщик.**

Workflow:

- **3D-Texturing - текстура по одному фото**
- **3D-Texturing_MV - текстура по 1-4 фото** (перед, спина, бока)
- **3D-Texturing_GGUF - облегчённая версия для 6-8 GB VRAM**
- **3D-Texturing_MV_GGUF - облегчённая версия для 6-8 GB VRAM**

При объёме видеопамяти менее 12 GB рекомендуется использовать GGUF-версии. При 12 GB и более — обычные версии, поскольку GGUF значительно медленнее.

**Workflow для генерации 3D-модели по изображению:** [sofiakholina-3D-Generation](https://github.com/sofiakholina/sofiakholina-3D-Generation).

## Установка

**Только для Windows, видеокарт NVIDIA с актуальным драйвером (от 6 GB VRAM для GGUF-версий, от 12 GB для остальных) и ComfyUI версии 0.45.0 или новее.**

Свободное место на диске: ComfyUI — около 6 GB, модели — около 42 GB для 4-х workflow (можно использовать только один).

### Автоматически

1. Установите ComfyUI: [Comfy Desktop](https://www.comfy.org/download), также подойдёт [ComfyUI Portable](https://github.com/Comfy-Org/ComfyUI/releases).
2. Скачайте этот репозиторий: зелёная кнопка **Code** вверху страницы → **Download ZIP**, распакуйте в любую папку. После успешной установки эту папку можно удалить (для Check.bat и Uninstall.bat скачайте архив заново).
3. Откройте нужный ComfyUI и запустите **Install.bat**, далее установщик задаст вопросы и сделает все сам.

   Если Windows покажет «Система Windows защитила ваш компьютер» — **Подробнее → Выполнить в любом случае**.

4. Workflow находятся в ComfyUI в левой панели **Рабочие процессы** (клавиша W в открытом Comfy).

**Для удаления** откройте нужный ComfyUI и запустите **Uninstall.bat**.

### Вручную

Выполните шаги из инструкции для нужного workflow в папке [manual](manual) (`Desktop` — для Comfy Desktop, `Portable` — для ComfyUI Portable). Эти же инструкции содержатся в заметках внутри workflow.

## Если не работает

Откройте нужный ComfyUI, запустите **Check.bat** и следуйте инструкциям. Если проблема осталась, найдите файл `diagnostic_report.txt` рядом с Install.bat или по пути из окна проверки, затем отправьте разработчику в [Telegram](https://t.me/sofiakholina).

## Известные особенности

- Если после 3D-Texturing_GGUF другой workflow в том же сеансе падает на Prep, закройте и снова откройте этот ComfyUI.
- Portable не запускается с ошибкой c10.dll — установите Microsoft Visual C++ Redistributable: https://aka.ms/vc14/vc_redist.x64.exe
- В старом интерфейсе Comfy (не Nodes 2.0) видны служебные настройки Save 3D — их не нужно менять.

## Лицензия

GPL-3.0 (файл LICENSE). Сторонние ноды, workflow и модели — со своими лицензиями, см. [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Ноды s_tools — [sofiakholina-s_tools](https://github.com/sofiakholina/sofiakholina-s_tools).

**FLUX Non-Commercial License:** полученные текстуры можно использовать в том числе коммерчески; сам запуск модели для платной работы лицензия не разрешает. Перед работой на заказ проверьте условия: https://github.com/black-forest-labs/flux2/blob/main/model_licenses/LICENSE-FLUX-NON-COMMERICAL

---

## English

**Texture your own 3D model from photos in ComfyUI. Includes four workflows and an installer.**

Workflows:

- **3D-Texturing - texture from one photo**
- **3D-Texturing_MV - texture from 1-4 photos** (front, back, sides)
- **3D-Texturing_GGUF - lighter version for 6-8 GB VRAM**
- **3D-Texturing_MV_GGUF - lighter version for 6-8 GB VRAM**

GGUF versions are recommended for GPUs with less than 12 GB VRAM. With 12 GB or more, use the standard versions, as GGUF is significantly slower.

**Workflows for generating a 3D model from an image:** [sofiakholina-3D-Generation](https://github.com/sofiakholina/sofiakholina-3D-Generation).

## Install

**Requires Windows, an NVIDIA GPU with an up-to-date driver (at least 6 GB VRAM for the GGUF versions, 12 GB for the others), and ComfyUI 0.45.0 or later.**

Free disk space: about 6 GB for ComfyUI and 42 GB for all four workflows’ models. You can use just one workflow.

Workflow notes are in Russian.

### Automatic

1. Install [Comfy Desktop](https://www.comfy.org/download) or [ComfyUI Portable](https://github.com/Comfy-Org/ComfyUI/releases).
2. At the top of this repository, click the green **Code** button and choose **Download ZIP**. Unzip it to any folder. You can delete this folder after a successful installation (download the archive again for Check.bat and Uninstall.bat).
3. Open the intended ComfyUI and run **Install.bat**. The installer will ask you a few questions and handle the rest.

   If Windows shows “Windows protected your PC”, select **More info → Run anyway**.

4. Find your workflows in the **Workflows** panel on the left. Press W while ComfyUI is open to show it.

**To uninstall**, open the intended ComfyUI and run **Uninstall.bat**.

### Manual

Follow the instructions for your workflow in the [manual](manual) folder (`Desktop` for Comfy Desktop, `Portable` for ComfyUI Portable). The same instructions are available in the notes inside each workflow.

## Troubleshooting

Open the intended ComfyUI, run **Check.bat** and follow the instructions. If the issue persists, find `diagnostic_report.txt` next to Install.bat or at the path shown by Check, then send it to the developer on [Telegram](https://t.me/sofiakholina).

## Known issues

- If a different workflow fails at Prep after 3D-Texturing_GGUF in the same session, close and reopen that ComfyUI installation.
- Portable fails with a c10.dll error: install the Microsoft Visual C++ Redistributable: https://aka.ms/vc14/vc_redist.x64.exe
- In the legacy Comfy UI (not Nodes 2.0) the internal settings of Save 3D are visible; you don't need to change them.

## License

GPL-3.0 (see LICENSE). Third-party nodes, workflows and models keep their own licenses, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). s_tools nodes: [sofiakholina-s_tools](https://github.com/sofiakholina/sofiakholina-s_tools).

**FLUX Non-Commercial License:** the textures you get may be used commercially; running the model itself for paid work is not allowed by the license. Check https://github.com/black-forest-labs/flux2/blob/main/model_licenses/LICENSE-FLUX-NON-COMMERICAL before client work.
