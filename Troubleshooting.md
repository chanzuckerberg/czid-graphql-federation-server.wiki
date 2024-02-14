# GraphQL IDE / Playground

## Required CSRF header(s) not present (this is deprecated as of Feb 14 2024)

To fix this error, add the following header in the headers tab:

```
{
  "x-graphql-yoga-csrf": "csrf"
}
```


# Unit Testing

## To update the snapshot tests within the docker container run:
```
docker compose run gql npm test -- -u
```