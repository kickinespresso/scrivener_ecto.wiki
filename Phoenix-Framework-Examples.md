# Phoenix Framework Examples

Simple paginate query based on the generated boilerplate `list_your_resource` function that the Phoenix Framework Generators create

```elixir
  alias  MyApp.Person
  ...
  
  @doc """
  Returns the list of people by page.

  ## Examples

      list_people_page(_params)
      [%Person{}, ...]

  """
  def list_people_page(params) do
    Repo.paginate(Person, params)
  end
  ```
  
A slightly more complex query that uses an Ecto query string  
  
```elixir
  
  alias  MyApp.Person
  ...
  
  @doc """
  Returns the list of people by page descending.

  ## Examples

      list_people_page_desc(_params)
      [%Person{}, ...]

  """
  def list_people_page_desc(params) do
    query = from(p in Person, order_by: [desc: :inserted_at])
    Repo.paginate(query, params)
  end
  
```  
