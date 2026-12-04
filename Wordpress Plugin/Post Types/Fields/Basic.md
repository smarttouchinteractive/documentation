---
order: 40
---

# Text, numbers, dates, and simple values

These examples are field entries to put inside `fields`. See [common field options](../index.md#common-field-options) for `label`, `help`, `span`, `default`, and other shared settings. Each example is a complete JSON object of field entries; you can select the entries you need.

## Text inputs

```json
{
  "name": {
    "label": "Display name",
    "type": "text",
    "placeholder": "Enter a name",
    "required": true,
    "span": 6
  },
  "website": { "label": "Website", "type": "url", "placeholder": "https://" },
  "email": { "label": "Email", "type": "email" },
  "phone": { "label": "Phone", "type": "phone" },
  "alternate_phone": { "label": "Alternate phone", "type": "tel" },
  "summary": { "label": "Summary", "type": "textarea", "help": "A short plain-text description." },
  "description": { "label": "Description", "type": "richtext" }
}
```

| Type | In the CMS | Raw saved value / options |
| --- | --- | --- |
| `text` | Single-line text input. | String. Supports `placeholder`, `pattern`, `required`, and `default`. |
| `url` | URL input. | String. Supports the same simple-input options; browser URL validation applies. |
| `email` | Email input. | String. Supports the same simple-input options; browser email validation applies. |
| `phone`, `tel` | Telephone input; `phone` is rendered as `tel`. | String. Supports the same simple-input options. |
| `textarea` | Multiline plain-text input that grows as content is entered. | String. Supports `placeholder`, `required`, and `default`. |
| `richtext` | Rich text editor. | HTML string; supports `default`. Processed post data removes empty paragraph breaks. |

`pattern` is an HTML input pattern, not a server-side guarantee; support depends on the browser and input type. Defaults for the simple inputs and textareas are empty strings.

## Numbers

```json
{
  "price": {
    "label": "Price",
    "type": "number",
    "format": "usd",
    "placeholder": "0",
    "span": 6
  },
  "homes": { "label": "Number of homes", "type": "number", "format": "number", "span": 6 }
}
```

The CMS uses a number input. Values entered through it are saved as **strings**, for example `"125000"`, not necessarily JSON numbers. It supports the simple-input `default`, `placeholder`, `pattern`, and `required` settings.

`format: "usd"` shows a dollar icon and formats the corresponding list column as dollars. `format: "number"` formats a list column with separators. Both list formats convert to integers; neither changes the saved value.

## Dates and times

```json
{
  "opening_date": { "label": "Opening date", "type": "date" },
  "opening_time": { "label": "Opening time", "type": "time" },
  "opening_month": { "label": "Opening month", "type": "month" },
  "opening_year": { "label": "Opening year", "type": "year" },
  "appointment": { "label": "Appointment", "type": "datetime" },
  "event": { "label": "Event", "type": "datetime_range" }
}
```

| Type | In the CMS | Raw saved value / options |
| --- | --- | --- |
| `date` | Browser date input. | String, usually `YYYY-MM-DD`. Simple-input options apply. |
| `time` | Browser time input. | String, usually `HH:MM`. Simple-input options apply. |
| `month` | Browser month input. | String, usually `YYYY-MM`. Simple-input options apply. |
| `year` | Input declared with HTML type `year`. | String; unsupported browser input types fall back to text. Simple-input options apply. |
| `datetime` | Separate date and time inputs. | Object such as `{"date":"2026-12-04","time":"09:30"}`. Supports `required` and an object `default`. |
| `datetime_range` | From date/time and to date/time inputs. | Object with `date`, `time`, `todate`, `totime`; supports `required` and an object `default`. The UI labels the to-date optional when unchanged, but `required` is passed to all four inputs. |

No automatic timezone conversion is performed by these controls.

## Boolean and color

```json
{
  "featured": { "label": "Featured", "type": "boolean", "default": false },
  "accent": { "label": "Accent color", "type": "color" }
}
```

- **`boolean`**: editors toggle a checkbox. Saves `true` or `false`, defaulting to `false`; `help` appears with the label. Use it in [conditions](../index.md#common-field-options) or list filters.
- **`color`**: editors open a color picker and select a color, including alpha. Saves the selected color string, for example `"#ffffff"`. The color field does not initialize itself from `default`.

## Hidden and informational fields

```json
{
  "source": { "label": "Source", "type": "hidden", "default": "website" },
  "notice": { "label": "Notice", "type": "message", "message": "Review this information before publishing." },
  "note": { "label": "Note", "help": "A label and help without an input." }
}
```

- **`hidden`** initializes an absent value to `default` or `""` without displaying a control. It is not secret storage or an access control.
- **`message`** displays the `message` string as a full-width text notice; it has no input.
- **No `type`** displays a label and optional help without an input. Use it for informational text.
