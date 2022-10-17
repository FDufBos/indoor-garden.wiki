This is a quick overview of how Queries and Mutations work using React Query and Firebase!

## Queries
```javascript
import { useFirestoreQuery } from "@main/data-models";
import { GardenItem } from "@main/common-types";

const TestComponent = () => {
  const { data, isLoading, error } = useFirestoreQuery<GardenItem>(
    `users/${user.uid}/garden`,
    orderBy("timeCreated")
  );

  return (
    <div>
      {data && data.myString}
    </div>
  )
}
```
In the above example, I'm querying from the collection `users/${user.uid}/garden`. Under the hood, this is automatically turned into `collection(db, 'users/${user.uid}/garden')`.

The second argument are the query constraints, and work exactly like native firebase. You can pass in the exact same `where`, `orderBy`, and more clauses that you'd normally use!

Then, at the end of the day, you have `data`, `isLoading`, and `error` objects that are reactive! (As a bonus, the data is already typed properly, too)!


## Mutations
There are two types of mutation hook, one for adding and one for updating data.

### Add
```javascript
import { useFirestoreMutation } from "@main/data-models";
import { GardenItem } from "@main/common-types";

const TestComponent = () => {
  const { mutate, isLoading, error } = useFirestoreAddMutation(`users/${user.uid}/garden`);

  return (
    <button onClick={() => mutate({myString: "Hello World"}></button>
  )
}
```
In this example, the slug is still `users/${user.uid}/garden`.  You can call the mutate function, pass in some data, and a new document will be created for you!

### Update
The update mutation is more complicated. It takes in a `collectionSlug` as well as a document ref, which my look something like `doc(db, "cities", "LA")`. When called, instead of passing in the data directly, it must be passed in dot notation.

For example, the following object:
```javascript
{
    parent: {
        child: 'hello'
    }
}
```

would be updated with:
```javascript
{
    "parent.child": 'hello'
}
```

This is honestly pretty annoying, but it's the way firebase is setup 🤷‍♂️. You can read more about it [here](https://firebase.google.com/docs/firestore/manage-data/add-data#update-data)