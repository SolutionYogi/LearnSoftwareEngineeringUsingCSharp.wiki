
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