**FireHttp** extends Http class with user authentication keys and server base URL

## Usage

The usage of `FireHttp` is same as the normal `Http`. It is recommended to keep the usage of FireHttp in a service

#### Billing Service Example

```ts
import { Injectable } from '@angular/core';
import { FireHttp } from '../../auth/http/fire-http';

@Injectable()
export class BillingService {

  endpoint = '/pricing';

  constructor(private fireHttp: FireHttp) {
  }

  /** Get billing prices */
  getPricing() {
    /** the following line will use `http://dev.eyeseetea.com:5000/pricing` */
    return this.fireHttp.get(this.endpoint).map(res => res.json());
  }

  /** Update billing prices */
  updatePricing(pricing) {
    return this.fireHttp.patch(this.endpoint, pricing).map(res => res.json());
  }
}
```

