# haemoglobin

[![check](https://github.com/KaustubhRai-89/haemoglobin/actions/workflows/ci.yml/badge.svg)](https://github.com/KaustubhRai-89/haemoglobin/actions/workflows/ci.yml) ![MIT](https://img.shields.io/badge/license-MIT-blue) ![Windows](https://img.shields.io/badge/tried%20on-Windows-0078d4)

haemoglobin is a widget library for the Blood language.
It provides UI components built on top of Blood's `ui` package.

## Screenshots

![The widgets, each in its own window](screenshots/widgets.png)

## Install

Add the following to your `deps` array in `package.blood`:

```blood
Dep { name: "haemoglobin", source: .Git { url: "https://github.com/KaustubhRai-89/haemoglobin", tag: "v0.1.1" }, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
```

## Usage

```blood
namespace app

@derive(Copy, Eq) pub enum Msg { Sort(u64), Up, Down }
@derive(Copy) pub struct State {
    table: haemoglobin.data_table.TableState = haemoglobin.data_table.TableState {},
    count: u64 = 3u64,
}

priv fn sample_data() -> Vec<haemoglobin.data_table.Row> {
    let rows: Vec<haemoglobin.data_table.Row> = []
    rows.push(haemoglobin.data_table.Row.new(1u64, "Alice", 90u64))
    rows.push(haemoglobin.data_table.Row.new(2u64, "Bob", 75u64))
    rows.push(haemoglobin.data_table.Row.new(3u64, "Eve", 82u64))
    rows
}

fn draw(s: State, mut v: ui.View<Msg>) {
    let rows = sample_data()
    haemoglobin.data_table.data_table(mut v, "table", mut rows, s.table, |c: u64| Msg.Sort(c), { => Msg.Up }, { => Msg.Down })
}

fn on(mut s: State, move msg: Msg, mut _cmds: ui.Cmds<Msg>) {
    match move msg {
        Msg.Sort(col) => {
            if s.table.sort_col == col {
                s.table.dir = if s.table.dir == .Asc { .Desc } else { .Asc }
            } else {
                s.table.sort_col = col
                s.table.dir = .Asc
            }
        }
        Msg.Up => {
            if s.table.focus > 0u64 { s.table.focus -= 1u64 }
        }
        Msg.Down => {
            if s.table.focus + 1u64 < s.count { s.table.focus += 1u64 }
        }
    }
}

pub fn main() -> u8 {
    provide { ui.WindowHost } {
        ui.app.run("Data Table", 420.0, 300.0, State {}, draw, on)
    }
}
```

## Widgets

| Name | Description | Signature |
|---|---|---|
| command_palette | Command palette with a search field | `command_palette<Msg>(mut v: ui.View<Msg>, key: str, p: PaletteState, cmds: Vec<Command>, theme: ui.tokens.Theme, on_query: \|str\| -> Msg, on_pick: \|u64\| -> Msg)` |
| data_table | Sortable data table with keyboard focus | `data_table<Msg>(mut v: ui.View<Msg>, key: str, mut rows: Vec<Row>, state: TableState, sort: \|u64\| -> Msg, up: \|\| -> Msg, down: \|\| -> Msg)` |
| downloads_list | List of downloads with progress and cancel actions | `downloads_list<Msg>(mut v: ui.View<Msg>, key: str, downloads: Vec<Download>, state: DownloadsState, pick_cancel: \|u64\| -> Msg, pick_advance: \|u64\| -> Msg, reset: \|u64\| -> Msg)` |
| find_bar | Text search bar with match navigation | `find_bar<Msg>(mut v: ui.View<Msg>, key: str, s: FindState, changed: \|move str\| -> Msg, prev: \|\| -> Msg, next: \|\| -> Msg, close: \|\| -> Msg)` |
| search_field | Filterable text field with item selection | `search_field<Msg>(mut v: ui.View<Msg>, key: str, query: str, items: [str], sel: u64, open: bool, config: SearchConfig, on_query: \|move str\| -> Msg, on_select: \|u64\| -> Msg)` |
| sidebar | Collapsible sidebar with sections and items | `sidebar<Msg>(mut v: ui.View<Msg>, key: str, sections: [SidebarSection], state: SidebarState, pick: \|u64\| -> Msg, toggle: \|u64\| -> Msg)` |
| split_pane | Two panels; the left one is widened or narrowed with buttons | `split_pane<Msg>(mut v: ui.View<Msg>, key: str, left_width: f32, config: SplitPaneConfig, on_widen: \|()\| -> Msg, on_narrow: \|()\| -> Msg, on_reset: \|()\| -> Msg)` |
| status_bar | Status indicator with action label | `status_bar<Msg>(mut v: ui.View<Msg>, key: str, data: StatusBarData, state: StatusBarState, pick: \|u64\| -> Msg)` |
| tree_view | Hierarchical tree with expand/collapse and selection | `tree_view<Msg>(mut v: ui.View<Msg>, key: str, tree: TreeState, pick: \|u64\| -> Msg)` |
| virtual_list | Scrollable list rendering only visible rows | `virtual_list<Msg: Copy>(mut v: ui.View<Msg>, key: str, total_rows: u64, row_height: f64, viewport_height: f64, overscan: u64, scroll_y: f64, up: Msg, down: Msg, page_up: Msg, page_down: Msg, pick: \|u64\| -> Msg)` |

## Limits

Tried on Windows only.

## Licence

MIT
