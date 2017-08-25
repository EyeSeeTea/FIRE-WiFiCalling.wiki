
To check if user is logged in, you can request the auth state from the store

#### Example of listening to auth state

```ts
import { Subscription } from 'rxjs/Subscription';
import { getLoggedIn } from '../auth/reducers';

export class SomeComponent {

   authObs: Subscription;
   $authState = this.store.select(fromAuth.getLoggedIn);

   constructor(private store: Store<any>) {
   }

   ngOnInit() {
      this.authObs = this.authState$.subscribe(authed => {
         console.log('auth state:', authed);
      });
   }

   ngOnDestroy() {
      this.authObs.unsubscribe();
   }
}
```
The code above will keep listening for state changes so you probably want to `unsubscribe()` from the store when the component is destroyed.


#### Example of getting loggedIn value without listening
```ts
import { getLoggedIn } from '../auth/reducers';

export class SomeComponent {

   $authState = this.store.select(fromAuth.getLoggedIn);

   constructor(private store: Store<any>) {
   }
 
   ngOnInit() {
      this.authObs = this.authState$.take(1).map(authed => {
         console.log('auth state:', authed);
      }).subscribe();
   }
}
```
If `take(1)` is used, there is no need to unsubscribe anymore, it will take only one value and close.

Auth state looks like this 

```
state: {
   auth: {
      status: {
         loggedIn: boolean,
         user: User
      },
      authPage: {
         error: any,
         pending: boolean
      }
   },
   ....
}

```

![screenshot](https://preview.ibb.co/cEmqj5/Selection_022.png)

