
Mockito
```java
@Mock
List<Int> myList = new ArrayList<>();
```

Instead of:

```java
List<Int> myList = Mockito.mock(ArrayList.class);
```

```java 
@BeforeEach
public void setUp() {
  MockitoAnnotations.openMocks(this);
  
  // Mocking the repository as a set of recipe with one recipe
  Set<Recipe> test = new HashSet<>();
  test.add(new Recipe());
  when(repo.findAll()).thenReturn(test);  

  // check whether .findAll() on repo has been called once and only once.
  verify(repo, times(1)).findAll();
}

@Test
void test() {
  Iterable<Recipe> recipes = repo.findAll();
  assertEquals(1, recipes.spliterator().estimateSize());
}
```
Argument matchers:
```java
verify(model, times(1)).addAttribute(ArgumentMatchers.eq("recipes"), ArgumentMatchers.anyIterable());
```

Argument captor:
```java
...
ArgumentCaptor<Iterable<Recipe>> recipesCaptor = ArgumentCaptor.forClass(Iterable.class);
...
@Test
public void test() {
  ...
  verify(model, times(1)).addAttribute(ArgumentMatchers.eq("recipes"), recipesCaptor.capture());
  assertEquals(2, recipesCaptor.getValue().spliterator().estimateSize());
}
```


@AfterEach
