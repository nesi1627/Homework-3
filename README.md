using System;
using System.Text;
EX1
class Program
{
    static void Main()
    {
        string word = Console.ReadLine();
        int n = int.Parse(Console.ReadLine());

        string result = "";

        for (int i = 0; i < n; i++)
        {
            if (i > 0)
                result += " - ";

            result += word;
        }

        Console.WriteLine(result);

        StringBuilder builder = new StringBuilder();

        for (int i = 0; i < n; i++)
        {
            if (i > 0)
                builder.Append(" - ");

            builder.Append(word);
        }

        Console.WriteLine(builder.ToString());
    }
}

EX2

using System;

class Program
{
    static void Main()
    {
        string input = Console.ReadLine();

        string[] names = input.Split(',');

        foreach (string name in names)
        {
            if (name.Length >= 3 &&
                name.Length <= 16 &&
                char.IsLetter(name[0]) &&
                !name.Contains(" "))
            {
                Console.WriteLine(name);
            }
        }
    }
}
