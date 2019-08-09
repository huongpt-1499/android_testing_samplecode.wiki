Most of the times Mockito when() method is good enough to mock an object’s behavior. But when we have to mock a void method, we can’t use when().

## Mockito Mock Void Method
Mockito provides following methods that can be used to mock void methods.

doAnswer(): We can use this to perform some operations when a mocked object method is called that is returning void.
doThrow(): We can use doThrow() when we want to stub a void method that throws exception.
Let’s create a simple class with a void method that we will mock in our test classes.

~~~java
package com.journaldev;

public class Employee {

	private String name;

	public String getName() {
		return name;
	}

	public void setName(String name) {
		if (name == null)
			throw new IllegalArgumentException("Employee Name can't be null");
		this.name = name;
	}

}
~~~

## Mockito mock void method example
Mockito doAnswer() method takes Answer as argument. It’s a functional interface so we can use lambda expression for its implementation.

~~~java
doAnswer((i) -> {
	System.out.println("Employee setName Argument = " + i.getArgument(0));
	assertTrue("Pankaj".equals(i.getArgument(0)));
	return null;
}).when(emp).setName(anyString());
~~~
Notice that return null statement is required since we are mocking void method.

## Mockito mock void method with exception
Below code snippet shows how to use doThrow() method to mock void methods with the exception.

~~~java
doThrow(IllegalArgumentException.class).when(emp).setName(null);
~~~

## JUnit Mockito mock void method example
Here is a complete example in JUnit where I am using Mockito to mock void method.

~~~java
package com.journaldev.mockito.voidmethod;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.doAnswer;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

import org.junit.jupiter.api.Test;

import com.journaldev.Employee;

class JUnitMockitoVoidMethod {

	@Test
	void test_mockito_void() {
		Employee emp = mock(Employee.class);

		doThrow(IllegalArgumentException.class).when(emp).setName(null);

		doAnswer((i) -> {
			System.out.println("Employee setName Argument = " + i.getArgument(0));
			assertTrue("Pankaj".equals(i.getArgument(0)));
			return null;
		}).when(emp).setName(anyString());

		when(emp.getName()).thenReturn("Pankaj");

		assertThrows(IllegalArgumentException.class, () -> emp.setName(null));

		emp.setName("Pankaj");
		assertEquals("Pankaj", emp.getName());
	}

}
~~~

