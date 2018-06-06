## Install the library

- `yarn add react-apollo-form`
OR
- `npm i react-apollo-form`

then, add to your `package.json` `scripts` section:

```json
"react-apollo-form": "react-apollo-form fetch-mutations <graphqlEndpoint> <outpurDir>"
```


- `graphqlEndpoint` should be the url of your GraphQL API, ex: `"http://localhost:3000/graphql"`
- `outpurDir` should be the path where files will be generated, ex: `"./src/core/forms"`

-----------------


## Generating "meta" files

Just run `npm run react-apollo-form`.

You should see 3 steps : "schema download", "mutations types generations", "json schema generation".

If the commands do not finish with "Done.", please check:
- that your GraphQL server is accessible (up and without authentication)
- that your GraphQL server has 'introspection' enabled !
- that the `outputDir` is writable


-----------------

## Configuring a "Form component"

`react-apollo-form` expose a `configure(options)` function with the following options:

```ts
interface ApolloFormConfigureOptions {
    client: ApolloClient<any>;
    jsonSchema: JSONSchema6;
    theme?: ApolloFormConfigureTheme;
}
```

- `client` is necessary in order to call the mutation when a form submit
- `jsonSchema` is necessary for extract mutation arguments as form fields
- `theme` is optional (see "Theming")

**TypeScript Tips**

For TypeScript users, `configure()` takes a "type arguments" for mutations names union types.
The script generates 3 files, including a `mutations.d.ts` that expose a `ApolloFormMutationNames` type.

Providing `ApolloFormMutationNames` to `configure()` will allow nice autocomplete when building a form (see next section)


### Usage

```ts
import * as React from 'react';
import { configure } from 'react-apollo-form';
import { client } from './apollo'; // a file thats export a configured Apollo Client


const jsonSchema = require('./core/apollo-form-json-schema.json');

export const ApplicationForm = configure<ApolloFormMutationNames>({
    // tslint:disable-next-line:no-any
    client: client as any,
    jsonSchema
});
```


-----------------

## Build your first form

We now have a fresh `<ApplicationForm>` form component.

Here are the available props: 

```ts
type ApolloFormProps<MutationNamesType> = {
    data: any;
    config: ApolloFormConfig & { mutation?: { name: MutationNamesType } };
    ui?: UiSchema & ApolloFormUi;
    title?: string;
    subTitle?: string;
    onSave?: (data: object) => void;
    onCancel?: () => void;
    children?: React.SFC<ApolloRenderProps>;
    liveValidate?: boolean;
}
```

### Props

<table>
    <tr>
        <th>Prop</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code>data</code></td>
        <td>initial data to fill the fields</td>
    </tr>
    <tr>
        <td><code>config</code></td>
        <td>There is two types of <code>config</code>, see below the table</td>
    </tr>
    <tr>
        <td><code>ui</code></td>
        <td>same as <code>react-jsonschema-form</code>, see below the table</td>
    </tr>
    <tr>
        <td><code>title</code></td>
        <td>Form title (<code>string</code>)</td>
    </tr>
    <tr>
        <td><code>subtitle</code></td>
        <td>Form subtitle (<code>string</code>)</td>
    </tr>
    <tr>
        <td><code>onSave</code></td>
        <td>callback after save (<code>(data: object) => void</code>)</td>
    </tr>
    <tr>
        <td><code>onCancel</code></td>
        <td>callback on cancel action (<code>() => void</code>)</td>
    </tr>
    <tr>
        <td><code>liveValidate</code></td>
        <td>should the form run validation on user actions or on submit ? (<code>boolean</code>, default: <code>false</code>)</td>
    </tr>
</table>

### `Props.config` : `ApolloFormConfig`

There is two config mode: 

- form from mutation: `ApolloFormConfigMutation`
- form from raw schema: `ApolloFormConfigManual`

**ApolloFormConfigMutation**

Given a mutation name and document, `ApolloForm` will fetch mutations `arguments` and "convert" them to form fields (as JSON Schema properties).

`ApolloForm` will call `mutation.document` to save data on submit.

```ts
interface ApolloFormConfigMutation extends ApolloFormConfigBase {
    mutation: {
        name: string; // mutation name
        document: DocumentNode; // mutation document
        // apollo mutation options
        variables?: object;
        context?: object;
        refetchQueries?: string[] | PureQueryOptions[] | RefetchQueriesProviderFn;
    };
}
```


**ApolloFormConfigManual**

If your form is not linked directly to a mutation, you can switch to "manual mode" by passing a raw JSON Schema and a callback to `saveData` on submit.

```ts
interface ApolloFormConfigManual extends ApolloFormConfigBase {
    schema: JSONSchema6;
    saveData: (formData: any) => any;
}
```