By default, `<ApolloForm>` do not display errors.

To enable it, you should provide some options to `ui` prop.

There is 2 errors modes `list` or `inline`.

The `ui` have 3 properties specific to error management:

```ts
type ApolloFormUi = {
    showErrorsList?: boolean; // show error list at the top of the form
    showErrorsInline?: boolean; // show error at field level
    errorListComponent?: ErrorListComponent; // provide a custom component for error list
};
```

----------

## Error list


### custom ErrorList Component

The component will receive `ErrorListComponentProps`:

```ts
type ErrorListComponentProps = {
    errors: ReactJsonschemaFormError[];
    errorSchema: object;
    schema: object;
    uiSchema: UiSchema;
    formContext: object;
}
```

**Example of `ErrorList component`**

```ts
import * as React from 'react';
import { ErrorListComponent } from 'react-apollo-form';
import { Message } from 'semantic-ui-react';

const ErrorList: ErrorListComponent = p => (
    <Message
        error={true}
        visible={true}
        header="There was some errors"
        list={p.errors.map(e => e.message)}
    />
);
```


----------

## Inline Errors