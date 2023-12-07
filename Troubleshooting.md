# GraphQL IDE / Playground

## Required CSRF header(s) not present

To fix this error, add the following header in the headers tab

```
{
  "x-graphql-yoga-csrf": "csrf",
}
```
