+++
title = "llm.tainted? => true"
date = 2026-09-27
draft = false

[extra]
toc = false
comment = false
+++

A long time ago I used to work on information flow control, or IFC, which encompasses a family of language-based techniques to track and secure the flow of information in an application. One of the more common techniques within the IFC space is known as taint tracking, which I first discovered when learning Ruby.

It worked something like this: if the application ever asked for input from a user, the user’s input would be treated as an untrusted, or *tainted* object, as there’s a chance the user could be *evil* and provide a malicious value:

{% <sidenoted note='`gets` totally non-obviously means to get a string from stdin in Ruby'> %}

```ruby
user_first_name = gets
```

{% </sidenoted> %}

Here, since `user_first_name` comes from user input, it is marked tainted. So if we call `tainted?` on the object, Ruby would say, why yes! it is tainted! it came from a maybe-evil user!

```ruby
user_first_name.tainted?
=> true
```

And then the interesting thing, and where the information *flow*, comes in, is that taintedness transparently propagate to all objects that derive from a tainted object:

```ruby
formatted_first_name = user_first_name.capitalize
formatted_first_name.tainted?
=> true
```

The neat part is that this taint tracking was done deep inside the Ruby interpreter itself, without functions or the code author needing to know about taints at all. For instance, this `capitalize` function transparently passed the taint from the input `user_first_name` to the output `formatted_first_name`, even though its implementation makes no reference to taint tracking.

The information flow *control* part came in when Ruby actually enforced certain policies based on the taintedness of an object. For instance, depending on the `$SAFE` environment variable, Ruby would put up a security boundary like preventing a syscall from running when passed a tainted input parameter. This helped, at least in concept, to mitigate classes of bugs that could have allowed a maybe-evil user to gain control of the machine running the code.

The last operation within Ruby's taint tracking system was to explicitly untaint an object, say after sanitizing the value, to stop the taint in its tracking:

```ruby
formatted_first_name.untaint
formatted_first_name.tainted?
=> false
```

Alas, being a 1-bit form of IFC, taint tracking was ultimately limited in its capabilities and it never hit widespread usage. Being part of the core language runtime also put a sizeable overhead on the performance and maintainability of the language. In 2022, taint tracking was pulled from the language.

You may be wondering why I bring up this minorly interesting anecdote about Ruby and IFC. As with most things in software lately, it comes from a recent observation about LLMs, in particular how they propagate "fuzziness" throughout a system in a similar manner to how Ruby propagated taintedness.

Prior to LLMs, the applications I worked on would be highly structured, concrete – the composition of a ton of different functions each defined with pre-declared input and output types. Those types told a story of how the application will proceed: you might not know what value will be returned from a function, or when a function will return, but you will know what shape of input to put in to receive some particular shape of output.

LLMs are… different. Types-wise, the input into an LLM is a string of bytes and its output is a string of bytes, and those types don’t tell us anything meaningful about what the LLM can or will do for a given input. Depending on the input string, an LLM may produce a research document, or clean up files on your hard drive, or run a daylight simulation over a 3D model of a building, or coordinate a sophisticated hack against a friendly company to steal the answer key to an exam – who knows!

This lack of meaningful types gives LLMs a “fuzzy” nature. They have virtually no contract on what they can receive as input, and no contract on what they can produce as output. Once you start building around even one LLM within an application, its “fuzziness” propagates: as classical-era coding has no answer for handling fuzzy types, every time you want to operate on an LLM's output you need to pull in *more* LLMs.{% <sidenote> %}I’ve commonly heard folks draw the distinction between LLMs and traditional code as being about non-determinism vs determinism. I don’t think this sufficiently describes the difference between them, as pre-LLM code frequently had to deal with non-determinism, and [LLMs can deterministically produce responses if you really want them to](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/).<br><br>Rather, LLMs break the dynamic of knowing what shape of output you might get for a particular shape of input. This is why I tend to think of the pair as being “fuzzy” vs "concrete", rather than non-deterministic vs deterministic.{% </sidenote> %}

As an example of this propagation, let’s consider a common user flow of using the Claude or ChatGPT app, say for a coding task:

You open up the editor. You splat some prompt in. Right away, your conversation gets indexed on the side with a short title summarizing the topic.

Wait – how do you write a concrete function that generates a ~3-10 word title of an arbitrary user input? I certainly don’t know how to do this! By virtue of working on a fuzzy problem -- open-ended chat conversation -- we immediately begot another fuzzy problem -- how to summarize it! Since this task is also fuzzy in nature, the app give this summarization problem to *another* LLM – separate from the one you’re chatting with – whose only job is to generate a title for your conversation.

This LLM-begets-LLM dynamic continues. While the main LLM preps its response to you, it emits a stream of thinking blocks. What is it thinking exactly? Well, the raw thoughts it produces can be strange, and verbose, and the closed-weights model providers treat raw chain-of-thought as trade secret, so instead you see on-going thought summaries instead. How are these summaries generated? Same as generating the conversation titles – by calling more LLMs.

You keep working in your coding session. A bunch of two-way protections are evaluated as messages fly back and forth -- each of your messages is screened for cybersecurity guardrails, and every action the LLM attempts to perform is checked against its own guardrails. How are these security checks done? Through a mix of static rules, ML classifiers, and of course, LLMs.

After a bunch of messages, your plan is in place and you want the LLM to accomplish some long-horizon work autonomously. Since you don’t want it to get off track, you reach for `/goal` mode and write a little definition of what it means for the work to be “done”. How will the harness know when the LLM has accomplished this goal? Surprise! Another LLM.

Phew, this goal is taking a while! So long that the context of the main LLM is getting perilously close to its upper bound before the model starts to become incoherent. The harness decides to compact the context down. How do you reduce the size of that context? Somehow all those bytes need to be converted to semantically-similar-but-physically-smaller bytes, so… it reaches for another LLM for this fuzzy fuzzy task.

And hooray the main LLM does meet its goal! It stages a chunk of code ready for review. While tests and static analysis can go far in making assertions about the code, there’s still that certain je ne sais quoi that comes from a free-form review. Humans can do this, but LLMs generate so much code that today the answer is rapidly turning into reviewing the PRs automatically with... more... LLMs.

But wait – an LLM code review will inconsistently produce good results, so it’s useful to filter and keep only high-quality feedback. How do you code up a way to measure and filter only the best comments? [By then asking a smarter LLM!](https://product.hubspot.com/blog/automated-code-review-the-6-month-evolution){% <sidenote> %}A wild plug for my coworkers appears!{% </sidenote> %}

Okay, I could ramble on, but I think you / I / we get the picture -- once you add one LLM into your application, suddenly you might find you need to add in a bunch more as fuzziness propagates.

The ability for LLMs to produce fuzzy outputs is of course very valuable — to our above example, I’ve been humbled and impressed by the code generated and reviewed by LLMs.{% <sidenote> %}I have also been unhumbled and unimpressed, too!{% </sidenote> %}

And while however useful these computations can be, sometimes one wishes to exit fuzzy-land and return to the land of the concrete, where things are clearly typed and those types carry actual meaning.

For an LLM, this typically means leaning on structured output to compel an LLM to produce output of a fixed shape. The underlying technique for this is constrained decoding where you first compile a grammar of an exact desired output schema, and then when running inference, mask out logits within the LLM’s tensors so that the model cannot provide a syntactically invalid output.

First, let’s just take a moment to appreciate how cool that is.

Second, we can see how it’s very useful, as it allows us to turn the LLM from being a pure fuzz machine into something interoperable with concrete code. Structured output allows us to selectively end the propagation of fuzz at the appropriate moments in a system, the moral equivalent to Ruby's `untaint` when sanitizing a tainted value.

With a bridge between the two worlds, we can write code and applications that flow between the two paradigms.

I see a lot of opportunity, both in my own work and across the industry, in being very intentional in where and how we do this. It's very easy to let fuzziness grow unbounded in a system if careful thought isn't put into where an LLM is and is not the right solution to a problem. I feel like every day I’m revisiting my work to redefine this boundary – reevaluating formerly rigid applications to be more fuzzy and compatible with the modern user’s expectations of free-flowing software, and trying to concretize the experiments that dialed fuzziness to 11 and left behind a muddied experience.

Ruby found that maintaining and bridging the two worlds of tainted and untainted data wasn’t worth the cost, in large part because the distinction didn't prove valuable enough. Fuzzy computation in contrast has shown its value, and given that it's here to stay, sooner or later we’ll all need to find our balance.
