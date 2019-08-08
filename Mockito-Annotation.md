Đầu tiên - Làm thế nào để có thể sử dụng các annotation với Mockito.
Để các chú thích này được bật, chúng tôi sẽ cần chú thích kiểm tra JUnit với runner - MockitoJUnitRunner như trong ví dụ sau
~~~java
@RunWith(MockitoJUnitRunner.class)
public class MockitoAnnotationTest {
    ...
}
~~~

Mặt khác, chúng ta cũng có thể cũng có thể kích hoạt các Annotation này bằng cách sử dụng MockitoAnnotations.initMocks() như trong ví dụ dưới
~~~java
@Before
public void init() {
    MockitoAnnotations.initMocks(this);
}
~~~

## @Mock Annotation
Chú thích được sử dụng rộng rãi nhất trong Mockito là @Mock. Chúng tôi có thể sử dụng @Mock để tạo và inject các trường hợp giả mà không cần phải gọi **_Mockito.mock(classToMock.class)_** theo cách thủ công. Trong ví dụ sau - chúng tôi sẽ tạo một ArrayList giả định theo cách thủ công mà không cần sử dụng chú thích @Mock:
~~~java
@Test
public void whenNotUseMockAnnotation_thenCorrect() {
    List mockList = Mockito.mock(ArrayList.class);
     
    mockList.add("one");
    Mockito.verify(mockList).add("one");
    assertEquals(0, mockList.size());
 
    Mockito.when(mockList.size()).thenReturn(100);
    assertEquals(100, mockList.size());
}
~~~
Và bây giờ, chúng tôi sẽ làm điều tương tự nhưng chúng tôi sẽ inject class mock bằng cách sử dụng chú thích @Mock:
~~~java
@Mock
List<String> mockedList;
 
@Test
public void whenUseMockAnnotation_thenMockIsInjected() {
    mockedList.add("one");
    Mockito.verify(mockedList).add("one");
    assertEquals(0, mockedList.size());
 
    Mockito.when(mockedList.size()).thenReturn(100);
    assertEquals(100, mockedList.size());
}
~~~
Lưu ý: Trong cả hai ví dụ, chúng tôi đã tương tác với Mock và xác minh một số tương tác này - chỉ để đảm bảo rằng Mock đó đang hoạt động chính xác.

##  @Spy Annotation
Bây giờ - hãy xem cách sử dụng chú thích @Spy để theo dõi một ví dụ hiện có. 
Trong ví dụ sau - chúng tôi tạo một Spy của List theo cách cũ mà không sử dụng chú thích @Spy:
~~~java
@Test
public void whenNotUseSpyAnnotation_thenCorrect() {
    List<String> spyList = Mockito.spy(new ArrayList<String>());
     
    spyList.add("one");
    spyList.add("two");
 
    Mockito.verify(spyList).add("one");
    Mockito.verify(spyList).add("two");
 
    assertEquals(2, spyList.size());
 
    Mockito.doReturn(100).when(spyList).size();
    assertEquals(100, spyList.size());
}
~~~
Vậy cũng với ví dụ đó, spy với một danh sách, nhưng sử dụng @Spy annotation
~~~java
@Spy
List<String> spiedList = new ArrayList<String>();
 
@Test
public void whenUseSpyAnnotation_thenSpyIsInjectedCorrectly() {
    spiedList.add("one");
    spiedList.add("two");
 
    Mockito.verify(spiedList).add("one");
    Mockito.verify(spiedList).add("two");
 
    assertEquals(2, spiedList.size());
 
    Mockito.doReturn(100).when(spiedList).size();
    assertEquals(100, spiedList.size());
}
~~~