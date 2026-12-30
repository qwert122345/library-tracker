# Library Tracker

A Figma plugin that shows which layers still use an old variable library, and swaps them to a new one.

> 피그마 파일에서 옛 라이브러리 변수를 아직 참조하는 레이어를 찾고, 새 라이브러리 변수로 바꿔 주는 플러그인입니다. [한국어 안내](#한국어)

## Why

You moved your file to a new library, but the old variable collection still shows up in the Appearance (mode) menu. Something is holding on to it, and it is usually hard to see: a hidden layer, a layer inside an instance, a few characters in a text layer, or a mode set directly on a frame.

Library Tracker lists every one of those layers so you can jump to it and fix it.

The plugin's interface is in Korean. This README gives the Korean button names next to the English ones.

## Features

### Scan

- Scan the current selection, the current page, or all pages
- Includes hidden layers and layers inside instances
- Finds variables used in fills, strokes, gradients, effects, layout properties, styles, and parts of a text layer
- Finds modes set directly on a layer or page
- Groups results by library, collection, and layer
- Lists the likely causes first: modes set directly, then hidden layers
- Rescan a single collection after you fix something
- Click a result to select the layer and zoom to it
- Filter by hidden layers or by collection
- Copy results as JSON or CSV

### Swap variables

- Replace variables from one library collection with variables from another
- Matches variables by name and type; pick the rest by hand or skip them
- Maps modes by name
- Shows a preview before anything changes
- Reports what was changed, skipped, or failed, then scans again
- Optionally includes layers inside instances (off by default)
- Undo the whole swap with one undo

### Unbind variables

- Disconnect layers from the old collection instead of swapping, and keep the current values

## Install

The plugin runs from source in the Figma desktop app. You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/qwert122345/library-tracker.git
cd library-tracker
npm install
npm run build
```

Then, in the Figma desktop app:

1. Open any design file.
2. Go to **Plugins → Development → Import plugin from manifest**.
3. Choose `manifest.json` in this folder.

## Usage

### Find what uses an old library

1. Run **Library Tracker**.
2. Choose a scope: current page (현재 페이지), all pages (전체 페이지), or selection (선택 영역). Then select **스캔** (Scan).
3. Open the old library in the results.
4. Click a layer to jump to it.

### Swap to a new library

1. Turn on the new library in your file's **Assets** panel.
2. Scan, then select **스왑** (Swap) next to the old collection.
3. Choose the new collection and check the matches. To disconnect instead of swapping, choose **⛓ 바인딩 해제** (Unbind).
4. To include layers inside instances, turn on **인스턴스 내부 포함**.
5. Review the preview, then select **적용** (Apply).

Try it on a duplicate of your file first. A swap can change many layers at once.

## Limitations

- Swaps variables only. For components and styles, use Figma's built-in **Swap library**.
- Variables used through a style or through another variable are found but not swapped.
- Variables hidden from publishing cannot be imported, so they cannot be swap targets.
- When a component comes from another library, swapping inside its instances creates overrides. Later library updates to those properties will not reach those instances.
- Removing or changing a mode can change how child layers look. The preview lists layers that keep an existing mode.
- If a library is turned off or no longer available, its name may appear as "Unknown library".

## Development

For swap rules and code structure, see the [detailed guide in Korean](docs/guide.ko.md).

```bash
npm run build
npm run typecheck
npm test
```

## Contributing

Bug reports and pull requests are welcome.

When you report a bug, include the steps to reproduce it and what you expected to happen. Remove confidential file, library, and layer names from screenshots and exports first.

Before you open a pull request, make sure `npm test` and `npm run build` pass.

## License

[MIT](LICENSE)

---

## 한국어

라이브러리를 새 버전으로 옮겼는데도 Appearance(모드) 메뉴에 옛 컬렉션이 남아 있을 때 씁니다. 숨김 레이어, 인스턴스 내부, 텍스트 일부, 직접 지정한 모드까지 찾아서 어떤 레이어가 원인인지 보여줍니다.

**설치**

1. 위 [Install](#install)의 명령어로 빌드합니다.
2. Figma 데스크톱 앱에서 **Plugins → Development → Import plugin from manifest**를 누릅니다.
3. 이 폴더의 `manifest.json`을 선택합니다.

**사용**

1. 범위를 골라 스캔합니다.
2. 결과에서 옛 라이브러리를 열고, 레이어를 눌러 이동합니다.
3. 새 라이브러리로 바꾸려면 컬렉션 옆 **스왑**을 누르고, 미리보기를 확인한 뒤 적용합니다. 연결만 끊으려면 대상에서 **⛓ 바인딩 해제**를 고릅니다.

한 번에 많은 레이어가 바뀔 수 있으니 복제본에서 먼저 써 보세요. 자세한 규칙은 [상세 안내](docs/guide.ko.md)에 있습니다.
