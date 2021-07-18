![https://gitlab.com/acaijs/modules/interfaces.git](https://img.shields.io/badge/a%C3%A7a%C3%ADjs-module-%238033BC?style=for-the-badge) ![https://www.npmjs.com/package/@acai/model](https://img.shields.io/npm/v/@acai/model?color=%2392CB0D&style=for-the-badge) ![https://www.npmjs.com/package/@acai/model](https://img.shields.io/npm/dm/@acai/model?color=%238033BC&style=for-the-badge) ![https://www.npmjs.com/package/@acai/model](https://img.shields.io/npm/l/@acai/model.svg?style=for-the-badge)

Models are a easy way to group your data with methods to format it, save and other crud operations.

## Usage
### Declare model
``` typescript
import Model from "@acai/model";

@Model.Table("user", "connection2")
export class User extends Model {
	@Model.Field()
	public id: string;

	@Model.Field()
	public name: string;

	@Model.Field()
	public email: string;

	@Model.Field()
	public avatar?: string;
}
```

### CRUD operations
``` typescript
// get
const user = await User.find("id");
const user2 = await User.query().where("name", "John").first();

// create/update
const user = new User();
await user.save();

// delete
const user = await User.find("id");
await user.delete();
```

## Extending types

### Types parts
- onCreate
When setting a field value into the model
- onSave
From model to database
- onRetrieve
From database to model
- onSerialize
From model to JS object