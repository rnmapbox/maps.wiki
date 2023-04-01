Using images/urls directly in styles

#### Deprecated:

   ```jsx
   <SymbolLayer style={{iconImage: require('foo.png')}} />
   ```

   ```jsx
   <SymbolLayer style={{iconImage: 'https://download.samplelib.com/png/sample-red-100x75.png'}} />
   ```

#### Replacement:

   ```jsx
   <Images images={{foo: require('foo.png')}} />
   <SymbolLayer style={{iconImage: 'foo'}}/>
   ```

   ```jsx
   <Images images={{foo: 'sample-red-100x75.png'}} />
   <SymbolLayer style={{'sample-red-100x75.png':   'https://download.samplelib.com/png/sample-red-100x75.png'}}/>
   ```

#### Why?

Required a lot of extra code, and it's esp. an issue since image loading is async, also it's a leaky abstraction as doesn't work with expressions:. The alternative is more flexible.
