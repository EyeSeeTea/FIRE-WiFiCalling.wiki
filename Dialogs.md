## Usage

First make sure `SharedModule` is imported in the module you are working in.

The dialog accepts title, content and an array of buttons.

Any button click will dismiss the dialog and returns the clicked button value as a result

**Dialog options:**

```ts
fireDialogOptions = {
  title: string,      // Dialog title
  content: string,    // Dialog body
  buttons: [
    { 
       label: string,    // Button text
       color: string     // Use any color name defined in variables.scss
       value: string     // Used for dialog result
    } 
  ]
}
``` 
## Examples

### Example for showing an error message: 

**Question (Jordi): is this up-to-date? It seems that instead of importing `DialogComponent` from `../shared/fire-dialog` one has to import `DialogComponent` from `../../shared/dialog/dialog`, at least that is currently the case in the development branch.**

```ts
import { ModalController } from 'ionic-angular';
import { DialogComponent } from '../shared/fire-dialog';

export class AnyComponent {

   constructor(private modalCtrl: ModalController) {
   }

   showErrorDialog(err) {
      const fireDialogOptions = {
         title: 'Error',
         content: err,
         buttons: [
           { label: 'Ok', color: 'link' }
         ]
      }; 
      this.modalCtrl.create(DialogComponent, fireDialogOptions).present();
   }
}
```

### Example for showing confirmation dialog with result

```ts
import { ModalController } from 'ionic-angular';
import { DialogComponent } from '../shared/fire-dialog';

export class AnyComponent {

   constructor(private modalCtrl: ModalController) {
   }

   showConfirmationDialog() {
      const fireDialogOptions = {
         title: 'Confirmation!',
         content: 'Are you sure?',
         buttons: [
           { label: 'Yes', value: 'yes', color: 'primary' },
           { label: 'No', value: 'no', color: 'danger' }
         ]
      }; 

      const confirmationDialog = this.modalCtrl.create(DialogComponent, fireDialogOptions);

      confirmationDialog.onDidDismiss(result => {
         if (result === 'yes') {
           // Yes clicked
         } else if (result === 'no') {
           // No clicked
         } else { 
           // Dimissed without button click
         }
      });

      confirmationDialog.present();
   }
}
```

**Another question (Jordi): it seems that there are no dialogs ready to show the errors as they appear in here for example: https://marvelapp.com/1d00fg0/screen/18291072**