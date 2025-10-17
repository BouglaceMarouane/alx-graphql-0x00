# alx-graphql-0x00
ALX GraphQuest: Exploring and Implementing GraphQL
## Task 1 — List of All Characters

### Objective
Retrieve a paginated list of characters from the Rick and Morty API.

### Query Used
```graphql
query {
  characters(page: Int) {
    info {
      count
      pages
      next
      prev
    }
    results {
      id
      name
      status
      image
    }
  }
}
