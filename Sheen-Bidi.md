(ported from https://sheenbidi.codeplex.com/)




Project Description
SheenBidi implements Unicode Bidirectional Algorithm available at http://www.unicode.org/reports/tr9. It is the world's most sophisticated implementaion which provides the developers an easy way to use UBA in their applications.

Here are some of the advantages of SheenBidi.

* Optimized to the core.
* Designed to be thread safe.
* Lightweight API for interaction.

Example
Here is a simple example that shows the usage of SheenBidi.

       
 		using System;
		using SheenBidi;
		public class Example
		{
			static RunAdapter runAdapter = new RunAdapter();
			static MirrorLocator mirrorLocator = new MirrorLocator();

			static void Main(string[] args)
			{
				string text = "یہ ایک (car) ہے۔";
				Paragraph paragraph = new Paragraph(text, BaseDirection.AutoLeftToRight);
				Line line = new Line(paragraph, 0, text.Length);

				runAdapter.LoadLine(line);
				foreach (RunAgent agent in runAdapter)
				{
					Console.WriteLine("Run Level: " + agent.Level);
					Console.WriteLine("Run Offset: " + agent.Offset);
					Console.WriteLine("Run Length: " + agent.Length);
					Console.WriteLine("Run Direction: " + (agent.IsRightToLeft ? "RTL" : "LTR"));
					Console.WriteLine();
				}

				mirrorLocator.LoadLine(line);
				foreach (MirrorAgent agent in mirrorLocator)
				{
					Console.WriteLine("Mirror Location: " + agent.Index);
					Console.WriteLine("Mirror Unicode: " + agent.Mirror);
					Console.WriteLine();
				}
			}
		}
		// The example displays the following output: 
		//      Run Level: 1
		//      Run Offset: 11
		//      Run Length: 5
		//      Run Direction: RTL
		//
		//      Run Level: 2
		//      Run Offset: 8
		//      Run Length: 3
		//      Run Direction: LTR
		//
		//      Run Level: 1
		//      Run Offset: 0
		//      Run Length: 8
		//      Run Direction: RTL
		//      Mirror Location: 11
		//      Mirror Unicode: 41
		//
		//      Mirror Location: 7
		//      Mirror Unicode: 40



Last edited Nov 27, 2014 at 8:08 PM by @mta452(https://github.com/mta452), version 2

