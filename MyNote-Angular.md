

# setup

```
npm install -g @angular/cli@12.0.0
ng new my-first-app --no-strict
ng serve
```

files:
* package.json - dependency

'''
# html
<input type="text" [(ngModel)]="name">
# module

import { FormsModule} from '@angular/forms';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule
  ],

'''