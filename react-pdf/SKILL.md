---
name: react-pdf
description: Reference documentation for @react-pdf/renderer to create PDF files using React
license: MIT
compatibility: opencode
metadata:
  audience: developers
  workflow: frontend-development
  tags: [react, pdf, renderer, javascript]
---

# React-pdf
React renderer for creating PDF files on the browser and server.

## Try it out!

### 1. Install React and react-pdf
Starting with react-pdf is extremely simple.

**Using npm**
```bash
npm install @react-pdf/renderer --save

```

**Using Yarn**

```bash
yarn add @react-pdf/renderer

```

**Using pnpm**

```bash
pnpm add @react-pdf/renderer

```

**Using Bun**

```bash
bun add @react-pdf/renderer

```

> **Note:** Since a renderer simply implements how elements render into something, you still need to have React to make it work (and `react-dom` for client-side document generation).

### 2. Create your PDF document

React-pdf exports a set of React primitives that enable you to render things into your document very easily. It also has an API for styling them, using CSS properties and Flexbox layout.

```jsx
import React from 'react';
import { Page, Text, View, Document, StyleSheet } from '@react-pdf/renderer';

// Create styles
const styles = StyleSheet.create({
  page: {
    flexDirection: 'row',
    backgroundColor: '#E4E4E4'
  },
  section: {
    margin: 10,
    padding: 10,
    flexGrow: 1
  }
});

// Create Document Component
const MyDocument = () => (
  <Document>
    <Page size="A4" style={styles.page}>
      <View style={styles.section}>
        <Text>Section #1</Text>
      </View>
      <View style={styles.section}>
        <Text>Section #2</Text>
      </View>
    </Page>
  </Document>
);

```

### 3. Choose where to render the document

React-pdf enables you to render the document in two different environments: web and server.

**Save in a file**

```jsx
import ReactPDF from '@react-pdf/renderer';

ReactPDF.render(<MyDocument />, `${__dirname}/example.pdf`);

```

**Render to a stream**

```jsx
import ReactPDF from '@react-pdf/renderer';

ReactPDF.renderToStream(<MyDocument />);

```

**Render in DOM**

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { PDFViewer } from '@react-pdf/renderer';

const App = () => (
  <PDFViewer>
    <MyDocument />
  </PDFViewer>
);

ReactDOM.render(<App />, document.getElementById('root'));

```

---

# Node API

## `renderToFile`

Helper function to render a PDF into a file.

**Usage**

```jsx
const MyDocument = () => (
  <Document>
    <Page>
      <Text>React-pdf</Text>
    </Page>
  </Document>
);

await renderToFile(<MyDocument />, `${__dirname}/my-doc.pdf`);

```

**Arguments**
| Prop name | Description | Default |
| :--- | :--- | :--- |
| `document` | Document's root element to be rendered | `undefined` |
| `path` | File system path where the document will be created | `undefined` |
| `callback` | Function to be called after rendering is finished | `undefined` |

## `renderToString`

Helper function to render a PDF into a string.

**Usage**

```jsx
const value = await renderToString(<MyDocument />);

```

**Arguments**
| Prop name | Description | Default |
| :--- | :--- | :--- |
| `document` | Document's root element to be rendered | `undefined` |

**Returns**

* String representation of PDF document

## `renderToStream`

Helper function to render a PDF into a Node Stream.

**Usage**

```jsx
const stream = await renderToStream(<MyDocument />);

```

**Arguments**
| Prop name | Description | Default |
| :--- | :--- | :--- |
| `document` | Document's root element to be rendered | `undefined` |

**Returns**

* PDF document Stream

---

# Components

## `Document`

This component represents the PDF document itself. It must be the root of your tree element structure. It should only have children of type `<Page />`.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `title` | Sets title info on the document's metadata | String | `undefined` |
| `author` | Sets author info on the document's metadata | String | `undefined` |
| `subject` | Sets subject info on the document's metadata | String | `undefined` |
| `keywords` | Sets keywords associated info on the document's metadata | String | `undefined` |
| `creator` | Sets creator info on the document's metadata | String | `"react-pdf"` |
| `producer` | Sets producer info on the document's metadata | String | `"react-pdf"` |
| `pdfVersion` | Sets PDF version for generated document | String | `"1.3"` |
| `language` | Sets PDF default language | String | `undefined` |
| `pageMode` | Specifying how the document should be displayed when opened | PageMode | `useNone` |
| `pageLayout` | This controls how (some) PDF viewers choose to show pages | PageLayout | `singlePage` |
| `onRender` | Callback after document renders. Receives document blob argument in web | Function | `undefined` |

## `Page`

Represents single page inside the PDF documents.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `size` | Defines page size. (e.g., "A4") | String, Array, Number, Object | `"A4"` |
| `orientation` | "portrait" or "landscape" | String | `"portrait"` |
| `wrap` | Enables page wrapping for this page | Boolean | `true` |
| `style` | Defines page styles | Object, Array | `undefined` |
| `debug` | Enables debug mode on page bounding box | Boolean | `false` |
| `dpi` | Enables setting a custom DPI for page contents | Number | `72` |
| `id` | Destination ID to be linked to | String | `undefined` |
| `bookmark` | Attach bookmark to element | String or Bookmark | `undefined` |

## `View`

The most fundamental component for building a UI, designed to be nested inside other views.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `wrap` | Enable/disable page wrapping for element | Boolean | `true` |
| `style` | Defines view styles | Object, Array | `undefined` |
| `render` | Render dynamic content based on context | Function | `undefined` |
| `debug` | Enables debug mode on view bounding box | Boolean | `false` |
| `fixed` | Render component in all wrapped pages | Boolean | `false` |
| `id` | Destination ID to be linked to | String | `undefined` |
| `bookmark` | Attach bookmark to element | String or Bookmark | `undefined` |

## `Image`

A React component for displaying network or local JPG or PNG images, as well as base64 encoded image strings.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `src` | Source of the image | Source object | `undefined` |
| `source` | Alias of src | Source object | `undefined` |
| `style` | Defines view styles | Object, Array | `undefined` |
| `cache` | Enables image caching between consecutive renders | Boolean | `true` |

**Source object types:**

* **String:** URL or filesystem path.
* **URL object:** `{ uri, method, headers, body }`.
* **Buffer:** Renders image directly from Buffer.
* **Data buffer:** `{ data: Buffer, format: 'png' | 'jpg' }`.
* **Function:** Returns any of the above.

## `Text`

A React component for displaying text. Supports nesting.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `wrap` | Enables/disables page wrapping for element | Boolean | `true` |
| `render` | Renders dynamic content based on context | Function | `undefined` |
| `style` | Defines view styles | Object, Array | `undefined` |
| `fixed` | Renders component in all wrapped pages | Boolean | `false` |
| `hyphenationCallback` | Specify hyphenation callback at a text level | Function | `undefined` |

## `Link`

A React component for displaying a hyperlink.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `src` | Valid URL or destination ID (prefixed with #) | String | `undefined` |
| `wrap` | Enable/disable page wrapping | Boolean | `true` |
| `style` | Defines view styles | Object, Array | `undefined` |

## `Canvas`

A React component for freely drawing any content on the page.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `style` | Defines view styles (must define width/height) | Object, Array | `undefined` |
| `paint` | Painter function (receives Painter object, availableWidth, availableHeight) | Function | `undefined` |

## `PDFViewer` (Web only)

Iframe PDF viewer for client-side generated documents.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `width` / `height` | Dimensions of embedded PDF iframe | String, Number | `undefined` |
| `showToolbar` | Render the toolbar | Boolean | `true` |

## `PDFDownloadLink` (Web only)

Anchor tag to enable generate and download PDF documents on the fly.

**Valid props**
| Prop name | Description | Type | Default |
| :--- | :--- | :--- | :--- |
| `document` | PDF document implementation | Document | `undefined` |
| `fileName` | Download PDF file name | String | `undefined` |
| `children` | Render prop or content | DOM node, Function | `undefined` |

---

# Hooks

## `usePDF` (Web only)

React hook API to access PDF creation capabilities.

**Usage**

```jsx
const [instance, update] = usePDF({ document });

```

**Instance object**

* `url`: Rendered document blob url.
* `blob`: Rendered document blob instance.
* `loading`: Boolean state.
* `error`: Error message.

---

# Styling

## `StyleSheet`

React-pdf uses CSS properties and Flexbox layout.

**`StyleSheet.create()`**

```jsx
import { StyleSheet } from '@react-pdf/renderer';

const styles = StyleSheet.create({
  page: { backgroundColor: 'tomato' },
  section: { color: 'white', textAlign: 'center', margin: 30 }
});

```

**Inline styling**

```jsx
<Page size="A4" style={{ backgroundColor: 'tomato' }}>

```

**Valid CSS properties (Subset)**

* **Flexbox:** `alignItems`, `flexDirection`, `justifyContent`, `gap`, etc.
* **Layout:** `bottom`, `position`, `top`, `width`, `height`.
* **Color:** `backgroundColor`, `color`, `opacity`.
* **Text:** `fontSize`, `fontFamily`, `textAlign`, `textTransform`.
* **Spacing:** `margin`, `padding` (and variations).
* **Borders:** `border`, `borderRadius` (and variations).
* **Transformations:** `transform` (rotate, scale, translate).

---

# Advanced Features

## Page wrapping

React-pdf has a built-in wrapping engine enabled by default.

* **Breakable components:** `View`, `Text`, `Link`.
* **Unbreakable components:** `Image`.

To disable wrapping:

```jsx
<Page wrap={false}>...</Page>
<View wrap={false}>...</View>

```

To force a page break:

```jsx
<Text break>Text on new page</Text>

```

## Fixed components

Render a component on all pages (headers/footers):

```jsx
<View fixed>
  <Text>Header</Text>
</View>

```

## Document Navigation

* **Destinations:** Set `id` on an element and link to it using `src="#id"` in a `<Link>`.
* **Bookmarks:** Use the `bookmark` prop on components to create a table of contents hierarchy.

## Dynamic content

Render dynamic text based on context (page numbers).

```jsx
<Text render={({ pageNumber, totalPages }) => (
  `${pageNumber} / ${totalPages}`
)} fixed />

```

## Hyphenation

Register a custom hyphenation callback:

```jsx
import { Font } from '@react-pdf/renderer';
import { hyphenateSync as hyphenateDE } from "hyphen/de";

Font.registerHyphenationCallback(word => {
  return hyphenateDE(word).split("\u00AD");
});

```

## Rendering large documents

For documents with 30+ pages, it is recommended to render inside a **Web Worker** to avoid blocking the main thread.

```

```