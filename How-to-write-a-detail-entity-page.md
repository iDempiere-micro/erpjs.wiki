For the detail-entity page see e.g. [CustomerDetail.svelte](https://github.com/iDempiere-micro/erpjs/blob/71de0493e9ae728fd06965128e62222e33db0ee6/clients/admin/src/pages/CustomerDetail.svelte).

Since the TypeScript optional chaining is not working yet in the Storybook, we need to provide some "safe" default value that both would be dereferenceable safely inside the HTML and provide the information about the data missing in fact.

As of now, we use this `{} as any` "hack" to initialize the default value for an entity so that you can then later safely type `customer.invoicingEmail` (for `let customer = {} as any;` initialization) together with testing if customer was actually loaded using `{:else if customer.id}` meaning testing if `id` is present on the loaded detail (will be always once the entity is loaded).

Please keep in mind unfortunately you also need to dereference manually any objects that are part of your loaded entity e.g. `let address = {} as any;` in our case with the customer or provide it as a part of the safe initialization with the entity store if used.
