Here is the ApiService.js file

```
import FetchClient from "./FetchClient"

export class ApiService extends FetchClient {
    constructor(credentials){
        super()
        this.creds = credentials
    }
}
```

There is two reasons why we need to extends our implementations of particular Apis services with ApiService

**Reason 1: credentials**

It's a design pattern. Just to ensure that developers will store every important secrets and links in variables


**Reason 2: extending FetchClient**

Extending FetchClient gives an access to predefined method like `GET`, `POST`. They are customizable and they've got implemented retry mechanism. Please check out the implementation of `FetchClient` and make sure that you understand it.

### Additional info
This is not a perfect implementation, so don't worry to make changes on your own or to contact me @jkopyto