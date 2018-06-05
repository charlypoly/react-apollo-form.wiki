Given the following configuration:

```ts
export const MyApplicationForm = configure<ApolloFormMutationNames>({
    client: client as any,
    jsonSchema
});
```

Just do:

```ts
MyApplicationForm.registerWidget('MyWidget', MyWidget);

// then use <MyApplicationForm>
```

**Warning: the registered widget can override an existing one and will be available for all `<MyApplicationForm>`**