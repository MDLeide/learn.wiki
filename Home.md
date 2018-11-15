# Introduction to Programming

*A basic introduction to programming, designed for someone eager to learn, but without any experience or exposure to the systems that make software live. All the concepts mentioned will be explained at some point, and there has been some thought given to the order of that, but feel free to click on the links to dig deeper.*

## A Program

A [program](https://en.wikipedia.org/wiki/Software) is created by a developer using code and then executed to perform some task. If you're writing code, you are now a developer. Programs do a lot of different things, and come in a lot of shapes and sizes. The notepad application you're using to read this is a program, there are many programs involved in sending an email, and Windows, the Operating System, is a program. Programs also come in very small sizes, which we'll see later when we make our first one.

## Code

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Learn.Con
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
            Console.ReadKey();
        }
    }
}
```

[Code](https://en.wikipedia.org/wiki/Source_code), or source code, is what we use to describe to the computer what we would like to have happen. There are a [lot of different kinds of code](https://en.wikipedia.org/wiki/List_of_programming_languages), called languages. Some of them are very different from one another in their appearance and syntax (the way the words of the language are arranged), some of them are designed to address a wide variety of problems, others are designed to focus on a single issue, solving it effectively and efficiently.

*We're going to dispense with the history lessons for the **most part** here, and focus on what we'll be using and how.*

Our language of choice is going to be C#. It is derived from C, one of the most important, influencial, and widely used languages in the world, [which influenced tons of other languages](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages). As such, it is referred to as a so-called 'c-style' language.

## From Here To There
There is a lot that goes in to turning some code in a piece of software that does something, no matter how simple that something is. Luckily, we live in a time where many smart people have colloborated and contributed solutions to lots of different problems, and, today, we have it pretty easy. Later on we'll get into the nitty gritty of what happens, but for now, we're going to use some very powerful tools to make things easy for us.

## The Integrated Development Environment

The Integrated Development Environment (IDE) is a piece of software that we will use to write our code. It's a lot like a regular text editor in many ways (like notepad or Word), but it provides a ton of stuff that makes programming easier and more efficient. We're primarily focused on the easier bit right now. We'll be using Visual Studio 2017 Community. It's free, and with a few exceptions, does exactly the same thing as VS17 Professional, which I use for work. [Download it!](https://visualstudio.microsoft.com/downloads/) (Click the 'Free Download' button under Community) When the download complete, double click the file and follow the instructions. It may ask to you to make some choices, just leave the defaults and click Next. If it asks you which version you want, make sure to choose Community. If there's trouble with this bit, let me know. You can [leave a message on GitHub](https://github.com/MDLeide/learn/issues/new) (you might need an account) or you can just email me  at mdleide@gmail.com.

## Making Something

Now it's time to get into it. 