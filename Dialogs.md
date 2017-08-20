 ## Dialogs

 #### Usage

First make sure `SharedModule` is imported in module your working in.

The dialog accepts title, content and an array of buttons.

Any button click will end in dismissing the dialog and returns the clicked button name as a result

Dialog Options format

```ts
fireDialogOptions = {
  title: string,      // Dialog title
  content: string,    // Dialog body
  buttons: { 
    label: string,    // Button text, also used as dialog result
    color: string     // Use any color name defined in variables.scss
  } 
}
``` 
 ### Examples

 #### Example for showing an error message: 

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

 #### Example for showing confirmation dialog with result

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
           { label: 'Yes', color: 'primary' },
           { label: 'No', color: 'danger' }
         ]
      }; 

      const confirmationDialog = this.modalCtrl.create(DialogComponent, fireDialogOptions);

      confirmationDialog.onDidDismiss(result => {
         if (result === 'Yes') {
           // Yes clicked
         } else if (result === 'No') {
           // No clicked
         } else { 
           // Dimissed without button click
         }
      });

      confirmationDialog.present();
   }
}
```
