# vamp_daisyui

Render native form controls, status messages and tables with daisyUI 5 from Blood views. Every helper returns typed `html.Html`. Labels, submitted values, errors, captions, headings and cell contents are escaped as text. The package depends only on Blood's `html` library and requests no runtime capabilities.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Use `vamp add daisyui --dry-run` to preview the CSS recipe changes before installation. Recompile the stylesheet with your own Tailwind workflow.

In a Vampiric app on Blood 0.0.24, add the package and check the app.

```sh
blood pkg add github:VampiricHQ/vamp_daisyui@v0.0.1
vamp check
vamp test
```

### Include the styles

Renderers supply HTML. Your app serves its own compiled stylesheet. Vampiric's journal recipe uses Tailwind CSS 4.3.5 and daisyUI 5.8.3 with an explicit list of components. If you already installed the extension through a CLI that updated `app/assets/vamp.css`, check the recipe for the following classes and rebuild.

For a manual installation, add this [Tailwind source directive](https://tailwindcss.com/docs/detecting-classes-in-source-files) alongside your existing view sources. Tailwind scans the app's views, while the helper classes live in the package cache.

```css
@source inline("btn btn-primary btn-secondary btn-error btn-ghost alert alert-info alert-success alert-warning alert-error badge badge-info badge-success badge-warning badge-error fieldset fieldset-legend label input input-error textarea textarea-error checkbox checkbox-error table table-zebra font-semibold w-full text-error overflow-x-auto");
```

If the [daisyUI plugin](https://daisyui.com/docs/config/) has an `include` list, keep your current modules and add the missing ones. The following is the complete block for an otherwise unmodified generated app. Keep your chosen themes and existing plugin path.

```css
@plugin "./daisyui.mjs" {
  themes: light --default, dark --prefersdark;
  include: rootcolor, properties, list, link, fieldset, input, textarea, button, checkbox, alert, badge, table, label;
}
```

With every plugin component enabled, leave the include list absent. These helpers assume unprefixed classes. Rebuild with your existing Tailwind workflow, keeping the upstream license notices. For the generated app, compile the entry point to `public/assets/vamp.css` before running `vamp assets build` to fingerprint the output. Repeat after changing the utility set. No browser script is required.

## Bind server validation in a view

Use this fragment inside a regular form in `app/views/events.blood`. The controller still owns parameter binding, authorization, CSRF protection and server validation. Pass only the rejected public values that a user may see again.

```blood
priv fn event_fields(title: str, error: Option<str>) -> html.Html fails { vamp_daisyui.ComponentError } {
    let name = vamp_daisyui.field(.{
        id: "event-title", name: "title", label: "Event title",
        value: title.clone(), hint: "Shown on the public calendar.", error: error.clone(),
    })?
    vamp_daisyui.group("Event", [name, vamp_daisyui.submit("Save", .Primary)])
}
```

* `field` accepts `.Text` (default), `.Email`, `.Multiline`, `.Password`, `.OneTimeCode` and `.Checkbox(checked)`. A required browser constraint is opt-in with `required: true`.
* Password and code inputs omit the value attribute even if a caller supplies one. The one-time code input is text with a numeric keyboard hint and one-time-code autofill. It preserves leading zeroes. Keep submitted secrets out of all messages and labels.
* Checked boxes post `"true"`. Bind an absent checkbox as false only for explicitly declared fields.
* Every field has a visible label and a matching ID. Hints and validation errors are linked through `aria-describedby`. Errors also set `aria-invalid`. Choose a unique ID per control and reserve its `-hint` and `-error` suffixes.
* IDs and names accept 1–64 ASCII letters, digits, underscores or hyphens per segment. A name can also use a single nested key such as `event[title]`. Invalid identifiers, blank labels and blank errors fail with `.Field`.

## Buttons and feedback

```blood
let save = vamp_daisyui.submit("Save", .Primary)
let waiting = vamp_daisyui.submit("Saving", .Primary, disabled: true)
let notice = vamp_daisyui.alert("Event saved.", .Success)
let status = vamp_daisyui.badge("Draft", .Warning)
```

Buttons submit the surrounding form. Supported styles are `.Default`, `.Primary`, `.Secondary`, `.Danger` and `.Ghost`. Disabled buttons use the native disabled attribute. Alerts and badges share `.Default`, `.Info`, `.Success`, `.Warning` and `.Error`. Use an alert for an important announcement and a badge for inline status.

## Data tables

Pass already authorized and formatted rows. Each row must match the number of columns. A blank caption, missing or blank column heading, or ragged row fails with `.Table`. Empty result sets keep their caption and headers.

```blood
let rows: Vec<Vec<str>> = [["Winter market", "24"], ["Community dinner", "8"]]
let events = vamp_daisyui.table("Event attendance", ["Event", "Guests"], rows, zebra: true)?
```

Rows render as plain text cells with column headers and a horizontally scrollable wrapper. Sorting, pagination and actions stay in the app.

Run `blood check && blood lint && blood test --engine native` in this package.
