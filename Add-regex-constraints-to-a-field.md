`config` prop can receive a `updateFields` property.

This properties is useful to update the form schema.

**Example**

```json
{
   updateFields: {
      'user.phone_number': { pattern: '(^[0-9\+]{5,}$)|(^[a-zA-Z0-9]{0}$)' }
   }
}
```

[More info](https://spacetelescope.github.io/understanding-json-schema/reference/regular_expressions.html)