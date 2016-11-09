If you are an API provider, and you want to help your users use your API in their favorite format, Console.REST comes as button that can be included in your API documentation.

## Simple Examples
### Remote URL
```html
<!-- add this to your document -->
<a class="oic-button"
    data-theme="#E13046"
    data-mode="url"
    data-url="https://api.apis.guru/v2/specs/xkcd.com/1.0.0/swagger.yaml">
    <img src="https://console.rest/github.io/assets/buttons/run_with_red.svg" style="border: none;" />
</a>
<script src="https://console.rest/github.io/libs/console-rest.js"></script>
```

### Inline Document
```html
<!-- some pre-existing curl/swagger/etc -->
<div class="curl-example">
  <pre>
    <code>
      curl -X GET "http://httpbin.org/get#/somestuff"
    </code>
  </pre>
</div>
<div class="curl-example">
  <pre>
    <code>
      curl -X GET "http://httpbin.org/get?timout=23&amp;other=42"
    </code>
  </pre>
</div>
...
<!-- add this to your document -->
<a class="oic-button"
    data-theme="#E13046"
    data-mode="selector"
    data-selector=".curl-example"
    data-name="HTTPBin API Resources">
    <img src="https://console.rest/github.io/assets/buttons/run_with_red.svg" style="border: none;" />
</a>
<script src="https://console.rest/github.io/libs/console-rest.js"></script>
```

### String Resource
```html
<!-- add this to your document -->
<a class="oic-button"
    data-theme="#E13046"
    data-mode="text"
    data-text="curl -X GET http://httpbin.org/get#/somestuff"
    data-name="HTTPBin API Resources">
    <img src="https://console.rest/github.io/assets/buttons/run_with_red.svg" style="border: none;" />
</a>
<script src="https://console.rest/github.io/libs/console-rest.js"></script>
```

## API Description
### Button attributes
#### Instantiation
- `class` **[required]**: the class attribute is used to detect which DOM elements are Console.REST buttons. It must be contain to the class `oic-button`. There can be more than one button on a page.

#### Metadata
- `data-theme`: the color of the the Console.REST modal. Use this option to blend the Console.REST modal even more into your design.
- `data-name`: a suggested name of the API. If none is provided, Console.REST will infer a name from the source file.

#### Data
- `data-mode` **[required]**: defines the way Console.REST must fetch the data (url, selector, text). It is used in combination with the corresponding `data-url`, `data-selector`, and `data-text`.
- `data-url`: the URL to get the source file from.
- `data-selector`: the querySelector to use to gather the source content from.
- `data-text`: a string to use as content.

#### Data Format
- `data-source-format`: the format of the source file. Can be any of `[swagger, curl, raml, postman]`. If no source format is provided, Console.REST will automatically try to infer the format from the structure of the source file.
- `data-source-version`: the format version of the source file.

## Advanced Usage
### Using Console.REST with React/Angular/etc.
Once `console-rest.js` is loaded, it will look for applicable DOM elements to bind an onClick listener to display the modal. Since this happens once the DOM Content is loaded (on the `DOMContentLoaded` event), it can occur before the applicable buttons are rendered if you are using DOM-modifying libraries.

It is however possible to programmatically bind the buttons to the modal once they are rendered by calling the `bindModalToButtons` method.

#### Example
```js
// ...
class ApiDoc extends Component {
  // ...
  componentDidMount() {
    window.ConsoleRest.ready.then(() => {
      window.ConsoleRest.bindModaltoButtons()
    })
  }
  // ...
}
// ...
```