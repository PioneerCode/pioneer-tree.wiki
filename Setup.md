### Requirements

- Angular 4 or greater

### Download

<a href="https://www.npmjs.com/package/@pioneer-code/pioneer-tree" target="_blank">npm</a>

```bash
npm i @pioneer-code/pioneer-tree
```

### Supply Module

For example, in SystemJS you would add the following mapping.

```javascript
'@pioneer-code/pioneer-tree': 'npm:@pioneer-tree/pioneer-tree/dist/bundles/pioneer-tree.umd.js'
```

### Import 

```javascript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import { PioneerTreeModule } from './lib/pioneer-tree.module';

@NgModule({
  imports: [
    BrowserModule,
    PioneerTreeModule
  ],
  declarations: [
    AppComponent
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }

```

### Styles

```html
<link rel="stylesheet" href="pioneer-tree.css">
```

### Basic Markup

For information on how to structure your HTML, head on over to the [HTML](HTML.md) page.