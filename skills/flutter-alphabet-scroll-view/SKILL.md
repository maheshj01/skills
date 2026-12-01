---
name: flutter-alphabet-scroll-view
description: Build an iOS contacts-style list with a letter sidebar using the alphabet_scroll_view Flutter package (AlphabetScrollView.builder, AlphabetScrollController). Use when the user wants an A–Z index, an alphabet scrollbar, a list grouped by first letter, jump-to-letter scrolling, sticky letter headers, or mentions alphabet_scroll_view / AlphabetScrollView, including migrating code from 0.x (AlphaModel, itemExtent, overlayWidget) to 1.0.
---

# Flutter AlphabetScrollView

`alphabet_scroll_view` shows a list grouped by first letter with a letter sidebar the user can tap or drag to jump to a letter, like the iOS contacts list. Since 1.0 the API works like `ListView.builder`.

## Installation

```bash
flutter pub add alphabet_scroll_view
```

```dart
import 'package:alphabet_scroll_view/alphabet_scroll_view.dart';
```

Requires Flutter 3.27 or later. Check the version in `pubspec.yaml` first: if the project is on 0.x, see [Migrating from 0.x](#migrating-from-0x).

## Quick start

Three required arguments: how many items, the text each item is grouped by, and how to build an item.

```dart
AlphabetScrollView.builder(
  itemCount: contacts.length,
  letterOf: (index) => contacts[index].name,
  itemBuilder: (context, index) => ListTile(
    title: Text(contacts[index].name),
  ),
)
```

How grouping works:

- Only the first character of `letterOf` is used, upper-cased.
- Characters not in `alphabet` (default `A`–`Z`, `#`) are grouped under `#`, shown last.
- Groups appear in `alphabet` order. Inside a group, items keep their index order. The widget never sorts or mutates your data, so sort it first if each group should be sorted.
- `itemBuilder` receives the original index into your data, not a position inside the group.

## Common patterns

### Contacts list with sticky headers

```dart
AlphabetScrollView.builder(
  itemCount: contacts.length,
  letterOf: (index) => contacts[index].name,
  sectionHeaderBuilder: (context, letter) => Container(
    // Sticky headers sit on top of items: give them an opaque background.
    color: Theme.of(context).colorScheme.surfaceContainerHighest,
    padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 4),
    child: Text(letter, style: Theme.of(context).textTheme.titleSmall),
  ),
  itemBuilder: (context, index) => ListTile(
    leading: CircleAvatar(child: Text(contacts[index].name[0])),
    title: Text(contacts[index].name),
  ),
)
```

Set `stickyHeaders: false` for headers that scroll away with their group.

### Jump to a letter from code, show the current letter

`AlphabetScrollController` extends `ScrollController`, so it also works anywhere a `ScrollController` does. Create it in `State`, dispose it in `dispose()`.

```dart
final _controller = AlphabetScrollController();

@override
void dispose() {
  _controller.dispose();
  super.dispose();
}

// In build:
AppBar(
  title: ValueListenableBuilder<String?>(
    valueListenable: _controller.activeLetter, // letter at the top of the list
    builder: (context, letter, _) => Text('Contacts · ${letter ?? ''}'),
  ),
  actions: [
    IconButton(
      icon: const Icon(Icons.flag),
      onPressed: () => _controller.animateToLetter('M'),
    ),
  ],
);

AlphabetScrollView.builder(controller: _controller, /* ... */);
```

Controller API:

| Member | Purpose |
| --- | --- |
| `jumpToLetter(letter)` | Scroll so the letter's group is at the top. |
| `animateToLetter(letter, duration:, curve:)` | Same, animated. Returns a `Future`. |
| `activeLetter` | `ValueListenable<String?>` of the group at the top. |
| `letters` | Letters that have items, in display order. |
| `indexOfLetter(letter)` | Index of the first item for a letter, or `null`. |

Letters are case-insensitive (`'m'` works). A letter without items scrolls to the next letter that has items, like iOS.

### React to sidebar selection

```dart
onLetterChanged: (letter) => analytics.log('jump', letter),
```

Called with the letter the list scrolled to, only when the user selects on the sidebar.

### Custom overlay and sidebar letters

```dart
AlphabetScrollView.builder(
  // ...
  overlayBuilder: (context, letter) => CircleAvatar(
    radius: 28,
    child: Text(letter, style: const TextStyle(fontSize: 24)),
  ),
  letterBuilder: (context, letter, state) => Text(
    letter,
    style: TextStyle(
      fontWeight:
          state == AlphabetLetterState.selected ? FontWeight.bold : null,
      color: state == AlphabetLetterState.disabled ? Colors.grey : null,
    ),
  ),
)
```

- `AlphabetLetterState` is `idle`, `selected` (under the finger, or the active letter when not touched) or `disabled` (no items; only with `showAllLetters: true`).
- To hide the overlay, return `const SizedBox.shrink()` from `overlayBuilder`.
- Defaults use theme colors, so they work in dark mode without configuration.

### Always show A–Z

```dart
showAllLetters: true, // letters without items are shown disabled
```

### Other alphabets

```dart
alphabet: const ['А', 'Б', 'В', 'Г', 'Д', /* ... */ '#'],
```

Anything that doesn't start with one of these letters goes under `#`.

### Fixed-height items

If every item has the same height, pass it. It's optional but makes layout cheaper and jumps exact on the first frame:

```dart
itemExtent: 72,
```

## Parameters

**Required:** `itemCount`, `letterOf`, `itemBuilder`.

**Sections and letters:** `sectionHeaderBuilder`, `stickyHeaders` (default `true`), `alphabet` (default `kDefaultAlphabet`), `showAllLetters` (default `false`).

**Sidebar:** `sidebarAlignment` (`SidebarAlignment.end` default; `start`/`end` follow text direction, so RTL flips them), `sidebarWidth` (24), `maxLetterExtent` (20), `letterBuilder`, `semanticsLabel`.

**Interaction:** `controller`, `onLetterChanged`, `overlayBuilder`, `enableHaptics` (default `true`).

**List:** `physics`, `padding` (around the list, not the sidebar), `itemExtent`, `keyboardDismissBehavior`.

## Migrating from 0.x

| 0.x | 1.0 |
| --- | --- |
| `AlphabetScrollView(list: items.map((e) => AlphaModel(e)).toList())` | `AlphabetScrollView.builder(itemCount: items.length, letterOf: (i) => items[i])` |
| `itemBuilder: (context, index, id)` | `itemBuilder: (context, index)`; read the item from your data with `index` |
| `itemExtent: 50` (required) | Remove it, or keep it as the optional `itemExtent` if items really are fixed height |
| `overlayWidget: (value) => ...` | `overlayBuilder: (context, letter) => ...` |
| `selectedTextStyle` / `unselectedTextStyle` | `letterBuilder: (context, letter, state) => ...` |
| `isAlphabetsFiltered: false` | `showAllLetters: true` |
| `alignment: LetterAlignment.right` | `sidebarAlignment: SidebarAlignment.end` |
| `LetterAlignment.left` | `SidebarAlignment.start` |

Also remove any `GlobalKey`-per-item or manual `ScrollController.jumpTo` code used to scroll to a letter: use `AlphabetScrollController.jumpToLetter` instead. In 0.x the letter passed to `overlayWidget` was lowercase; in 1.0 letters are upper-case.

## Common issues

### "Vertical viewport was given unbounded height" or the sidebar fails to lay out

The widget needs a bounded height, like any scroll view. Inside a `Column`, wrap it in `Expanded`. Inside another scroll view, give it a fixed height. `shrinkWrap` is not supported.

### Accented names land under `#`

`'Émile'` starts with `É`, which isn't in the default alphabet. Either add the letters to `alphabet`, or fold accents in `letterOf`:

```dart
letterOf: (i) => removeDiacritics(contacts[i].name), // e.g. package:diacritic
```

### Items inside a group are out of order

The widget keeps your index order inside a group. Sort the data before passing it:

```dart
contacts.sort((a, b) => a.name.toLowerCase().compareTo(b.name.toLowerCase()));
```

### Sticky headers show items through them

Give the header an opaque background color.

### Assertion: "An AlphabetScrollController can only be used by one AlphabetScrollView at a time"

Create one controller per `AlphabetScrollView`.

### Assertion: "AlphabetScrollController is not attached"

`jumpToLetter` / `animateToLetter` were called before the view was built or after it was removed. Call them from callbacks after the first frame, e.g. `WidgetsBinding.instance.addPostFrameCallback((_) => controller.jumpToLetter('K'))`.

## Example

Full contacts demo with headers, controller, custom overlay and alignment toggles: [example/lib/main.dart](https://github.com/maheshj01/alphabet_scroll_view/blob/master/example/lib/main.dart).
