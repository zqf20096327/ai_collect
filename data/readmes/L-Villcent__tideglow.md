<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/L-Villcent/tideglow/raw/media/title-dark.gif">
    <img src="https://github.com/L-Villcent/tideglow/raw/media/title-light.gif" width="860" alt="Tideglow">
  </picture>
</p>

<h3 align="center">Answers that arrive as light, and turn into interfaces you can use.</h3>

<p align="center">For chat apps and agents. Any model, any framework.</p>

<p align="center">English · <a href="README.zh.md">中文</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/L-Villcent/tideglow/raw/media/hero-dark.gif">
    <img src="https://github.com/L-Villcent/tideglow/raw/media/hero-light.gif" width="860" alt="A question in a chat. Light rises out of the message box, the words come out of it, then it divides and becomes a two-day plan.">
  </picture>
</p>

The model writes a little code between its paragraphs. Tideglow draws it while it is still being written: charts, plans, calculators, forms, recipes, diagrams. All of it runs in a sandbox, right there in the chat.

This is usually called **generative UI**; ChatGPT has it as **Intelligent UI**. Tideglow is an independent, open-source take on the idea for any model, and has no connection with OpenAI.

## Quick start

```sh
npm install @tideglow/ui @tideglow/light
```

**1. Tell the model.** Add the guide to your system prompt. It is roughly 7,000 tokens long and stays the same, so it can be cached.

```ts
import { getPrompt } from '@tideglow/ui/prompt'

const system = yourPrompt + '\n\n' + getPrompt({ locale: 'en' })
```

**2. Show the answers.** Hand over the whole text so far, as often as it grows.

```ts
import { createUI } from '@tideglow/ui'
import { createLight } from '@tideglow/light'

const light = createLight({ page, composer, chat })   // three elements you already have
const ui = createUI({ light, onAsk: (text) => send(text) })

light.on()
const message = ui.message(el, { id })
for await (const part of stream) message.update((text += part))
message.update(text, { done: true })
```

That is all. Your own Markdown renderer, colours, fonts and storage plug in through [a few options](packages/ui/README.md#options).

Two small chats to start from, one in plain JavaScript and one in React: [examples](examples).

With Vite 6 or 7, one more line [tells it where the engine is](packages/ui/README.md#files).

## Made to be used

Sliders move the numbers and the chart with them. Nothing goes back to the model. Pass a [store](packages/ui/README.md#options), and what people changed is still there when they come back to the chat.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/L-Villcent/tideglow/raw/media/use-dark.gif">
    <img src="https://github.com/L-Villcent/tideglow/raw/media/use-light.gif" width="860" alt="Two sliders for a dishwasher: loads per week and price. The years until it pays off, the savings and a line chart follow at once.">
  </picture>
</p>

<details>
<summary>What the model wrote for this</summary>

```jsx
const [week, setWeek] = useState(7)
const [price, setPrice] = useState(480)
const hours = Math.round(week * 52 * 0.6)
const save = Math.round(week * 52 * 0.33)
const [years, total] = [Array.from({ length: 11 }, (_, i) => i + ''), Array.from({ length: 11 }, (_, i) => Math.round(save * i - price))]

<Slider label="Loads per week" min={2} max={14} value={week} onChange={setWeek} unit="" />
<Slider label="Price of the machine" min={250} max={1200} step={10} value={price} onChange={setPrice} unit="€" />
<Stats items={[{ label: 'Pays off after', value: (price / save).toFixed(1), unit: 'years', tone: 'accent' }, { label: 'Saved per year', value: save, unit: '€' }, { label: 'Time saved per year', value: hours, unit: 'h' }]} />
<LineChart title="When it starts to pay" unit="€" labels={years} values={total} />
```

</details>

## More than 50 components

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/L-Villcent/tideglow/raw/media/kit-dark.gif">
    <img src="https://github.com/L-Villcent/tideglow/raw/media/kit-light.gif" width="860" alt="One after the other: a form with three posters, a flow chart, two charts, a drawing of the tides with a slider, a recipe for more people.">
  </picture>
</p>

| For | Components |
|---|---|
| **Numbers** | Stats, BarChart, LineChart, PieChart, ScatterChart, Heatmap, Split, Bars, Table |
| **Time** | Schedule, Plan, Calendar, Timeline, Timer |
| **Explaining** | Flow, Cycle, StepThrough, Tree, Layers, Quadrant, Compare, ProsCons, BeforeAfter |
| **Doing** | Slider, Stepper, Select, Tabs, Checklist, Quiz, Flashcards, Recipe |
| **Asking** | Form, Question, Ask |

Where none of these fits, the model draws its own with SVG and the same controls. You can add [components of your own](packages/ui/README.md#options), too.

## Real photos

The model writes a name, and a real photo of it appears, with its source below. A press on it shows the author and the licence.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/L-Villcent/tideglow/raw/media/photos-dark.webp">
    <img src="https://github.com/L-Villcent/tideglow/raw/media/photos-light.webp" width="860" alt="Three photos side by side: Belém Tower, a yellow tram in Lisbon, a plate of custard tarts. Below each one its name and its source.">
  </picture>
  <br><sub>Photos: <a href="https://commons.wikimedia.org/wiki/File:Torre_Bel%C3%A9m_April_2009-4a.jpg">Alvesgaspar</a> (CC BY-SA 3.0), <a href="https://commons.wikimedia.org/wiki/File:Lisbon-Day3-1_(34184431096).jpg">Ajay Suresh</a> (CC BY 2.0), <a href="https://commons.wikimedia.org/wiki/File:Pasteis_de_Belem.jpg">Mon Œil</a> (CC BY 2.0)</sub>
</p>

**Photos are off until you turn them on**, in two places:

```ts
import { wikimediaPictures } from '@tideglow/ui/pictures'

getPrompt({ locale: 'en', pictures: true })                    // tell the model
createUI({ findPicture: wikimediaPictures(), /* … */ })        // find the photos
```

**The source is yours to choose.** The one included looks in Wikipedia and Wikimedia Commons: no key, free licences only, so hardly any film posters or book covers. For your own library, a photo service or an image search, write the function yourself:

```ts
const findPicture = async ({ query, en }) => {
  const photo = await searchMyPhotos(query || en)
  return photo && { src: photo.url, credit: { name: 'My library', author: photo.author } }
}
```

- Return `null` if nothing fits, and the place for the photo folds up.
- `src` is an address that allows CORS, or a `Blob`.
- The names of the photos go to the source you chose. The one included sends nothing else of the conversation.
- Where browsers cannot reach Wikimedia, [your server can fetch the photos](packages/ui/README.md#photos).

## Light on its own

`@tideglow/light` has no dependencies and knows nothing about models. It fills the message box, stands low while people wait, and rises with plain text and any HTML.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/L-Villcent/tideglow/raw/media/light-dark.gif">
    <img src="https://github.com/L-Villcent/tideglow/raw/media/light-light.gif" width="860" alt="Light over a message box changes its colours and its look: inside the box, behind it, along its edge.">
  </picture>
</p>

```ts
light.hint(el, 'Thinking')        // while people wait
light.write(answer)               // running text comes out of the light
light.reveal(cards)               // so does any HTML
```

People who ask their system for less motion get plain fades. More in [packages/light](packages/light/README.md).

## Is it safe to run what a model writes?

The code never touches your page. It runs in a JavaScript engine compiled to WebAssembly, inside a worker, inside a sandboxed frame: no network, no storage, no access to the page. The one thing that leaves is the name of a photo, if you turned photos on. It can only describe what to draw, and that is checked against a list. Links, copying and sending need a real press by a person. [More about this](packages/ui/README.md#is-it-safe-to-run-what-a-model-writes)

## Size and browsers

| File | Size | Gzipped |
|---|---|---|
| `@tideglow/light` | 64 KB | 25 KB |
| `@tideglow/ui` | 520 KB | 138 KB |
| Its photo finder, if you use it | 7 KB | 3 KB |
| Its engine, loaded with the first interface | 1.2 MB | 404 KB |

Checked in Chrome and Edge, and at phone size with touch in Chrome's device emulation. Firefox, Safari and real phones have not been checked yet.

## Build it

```sh
npm ci
npm run build
```

## Licence

[MIT](LICENSE). The engine started from [OpenBlocks UI](https://github.com/XiaoDuoYa/openblocks-ui), at a commit published under MIT, and has been changed since. Icons are from [Lucide](https://lucide.dev). Details in [NOTICE](packages/ui/NOTICE).
