
public class C
{
    [Serializable]
    [CompilerGenerated]
    private sealed class <>c
    {
        public static readonly <>c <>9 = new <>c();

        public static Func<int, bool> <>9__0_0;

        internal bool <M>b__0_0(int x)
        {
            return x % 2 == 0;
        }
    }
	
    private sealed class ExpressionContainer
    {
        internal bool IsEven(int x)
        {
            return x % 2 == 0;
        }
    }	

    public void M()
    {
        IEnumerable<int> source = Enumerable.Range(1, 10);
        IEnumerable<int> enumerable = Enumerable.Where(source, <>c.<>9__0_0 ?? (<>c.<>9__0_0 = new Func<int, bool>(<>c.<>9.<M>b__0_0)));
    }
}


using System;
using System.Linq;

public class C {
    public void M() {
        var numbers = Enumerable.Range(1, 10);
        var evenNumbers = numbers.Where(x => x % 2 == 0);
    }
}


IEnumerable<T> : 'Marker Interface'

	IEnumerator<T> GetEnumerator();

	Type represents a stream of T. Infite stream. 
	
	
IEnumerator<T>
		
	bool MoveNext(); //Is there another item to iterate over?
	
	Property = T Current
	
	Reset
	
	
List<T> : IEnumerable<T>

Stack<T> : IEnumerable<T>

Queue<T> : IEnumerable<T>	

	A type can express that you can enumerate OVER me as one notion.
	v/s HOW TO actually enumerate. 
	
	IEnumerable<T>
	
		CONSUME twice. 
		
		
		var people = GetPeople(); // IEnumerable<Person>
		
		var nyPeople = people.Where(x = x.City == NYC");
		var njPeople = people.Where(x => x.State = "NJ");
		
		
FUNCTIONAL PROGRAMMING : FUNCTIONs that produces values. 

f(n) = n * 2; //PURE FUNCTION. NEVER ALTERS STATE. 

public int Double(int i)
{
	return i * 2;
}
		
		