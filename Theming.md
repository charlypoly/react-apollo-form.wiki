One particularity of [react-jsonschema-form](https://github.com/mozilla-services/react-jsonschema-form) is to separate "data structure" from "ui structure".

`<ApolloForm>` tries to simplify the logic around this by enabling "theming".

When configuring a Form component, you can pass a optional `theme` argument:

```ts
interface ApolloFormConfigureTheme {
    templates?: ApolloFormTheme['templates'];
    widgets?: ApolloFormTheme['widgets'];
    fields?: ApolloFormTheme['fields'];
    renderers?: Partial<ApolloFormTheme['renderers']>;
}
```

*(if `fields`, `templates`, `widgets` are unknown to you, please read [Understanding "react jsonschema form" in 2 minutes
](https://github.com/wittydeveloper/react-apollo-form/wiki/Understanding-%22react-jsonschema-form%22-in-2-minutes))*


Theme allows you to override rendering of core components: fields, templates and renderers.
Or add some custom widgets for complex properties or types.

## Build our custom theme with Semantic UI

