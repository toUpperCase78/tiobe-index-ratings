# TIOBE Index Ratings

**Index Ratings for Popular Programming Languages from TIOBE**

<!-- ![TIOBE Logo](https://i.ibb.co/J2JCXXF/tiobe-logo.png) -->
![TIOBE Logo](tiobe_index_logo.png)

TIOBE Index Rating (more formally, TIOBE Programming Community Index) is an indicator for measurement of the programming languages' popularity. It gets updated once every month (although the dates are not regular). 

The ratings are based on the number of talented engineers world-wide, courses and 3rd party vendors. To calculate the ratings, 25 search engines (e.g. Google, Bing, Yahoo!, Baidu) are also used. In order to qualify a language, it must have its own Wikipedia entry; the explanations must be stated clearly for being a programming language. Furthermore, it should be "Turing complete" and have at least 5000 hits for "language programming" for Google.
  
According to the authorities, this index is NOT an indication for the best programming language. Rather, it is a helpful measurement to choose the language strategically for software development.

## Source

All the datasets presented here are taken from this web site. Click the link for more information: https://www.tiobe.com/tiobe-index/

## IMPORTANT!

_I have no collaboration or contract with TIOBE company! I'm an independent data scientist who find these ratings data about many programming languages so intriguing and that's why, I've been managing this repo for several years. As you can guess, new ratings are published every month, and collect them here for easier access and better interpretation. Hopefully, I can broadcast these information to enthusiast programmer audience._

## Datasets

There are **two** main types of datasets available: 

**FIRST TYPE** contains all the ratings for popular programming languages, starting from June 2001. Surely, new lines are inserted when a new index rating is published monthly. New languages might be added later as inidividual columns once they've made to the top 20.

**SECOND TYPE** shows the ratings for top 20 programming languages that were presented to the monthly index list, starting from **September 2020** up to the latest month individually. Naturally, new ones will exist as separate datasets in monthly basis. After some time, the lists from the previous years are grouped together in their belonging directories. 

All rating values are carefully fetched by examining the graphical plots of all aforementioned programming languages.

Furthermore, there exist sub-types in this repo: **Very Long Term History** contains the rankings of popular programming languages according to the index as 5-year intervals (two versions for year 2023 and 2025, respectively) and **Programming Language of the Year** represents the list of programming languages entered the hall of fame by having the highest rise in ratings every year, since 2003.

## Analyses

**There are total of three analyeses available:** [February 2026](https://github.com/toUpperCase78/tiobe-index-ratings/blob/master/Tiobe_Index_Ratings_Analysis_(Feb2026).ipynb), 
[January 2023](https://github.com/toUpperCase78/tiobe-index-ratings/blob/master/Tiobe_Index_Ratings_Analysis_(Jan2023).ipynb) & 
[November 2020](https://github.com/toUpperCase78/tiobe-index-ratings/blob/master/Tiobe_Index_Ratings_Analysis_(Nov2020).ipynb). 

You can click on the corresponding notebook file (.ipynb) to inspect and see how the ratings for many programming languages have been changed in time: 

## Languages Being Tracked
  
In this repo, currently a total of 32 programming languages are being tracked monthly (starting from September 2020):
  
* `C`
* `Java`
* `Python`
* `C++`
* `C#`
* `Visual Basic`
* `JavaScript`
* `PHP`
* `R`
* `SQL`
* `Go`
* `Swift`
* `Perl`
* `Assembly Language`
* `Ruby`
* `MATLAB`
* `Groovy`
* `Rust`
* `Objective-C`
* `Dart`
* `Classic Visual Basic` (since October 2020)
* `PL/SQL` (since October 2020)
* `Delphi/Object Pascal` (since November 2020)
* `Transact-SQL` (since November 2020)
* `Fortran` (since April 2021)
* `Prolog` (since August 2021)
* `Lua` (since March 2022)
* `Scratch` (since October 2022)
* `COBOL` (since July 2023)
* `Julia` (since August 2023)
* `Kotlin` (since September 2023)
* `Ada` (since March 2025)

## HEADLINES

### December 2026: C# is losing ground to the leading languages

This month, C# has dropped below 3% market share for the first time since February 2019. This has happened only three times in the past 20 years. A clear gap is now emerging between C# and the four leading languages: Python, C, C++, and Java. We used to talk about the top five programming languages, but perhaps it is time to reconsider that terminology and refer to the top four instead.

There is no obvious explanation for why C# is losing ground. One possible contributing factor could be a gradual shift in software development from Windows to Linux. Developers who traditionally relied to Microsoft's Visual Studio ecosystem may be moving towards GCC and Clang for C++ development. Although C# and .NET are fully supported on Linux, C# is arguably not the most natural or obvious choice for developers working in that environment.

Elsewhere in the index, there are some interesting developments as well. Rust has re-entered the top 10, reaching its highest position ever at number 9. Quite remarkably, PHP has also made a comeback, returning to the top 10 this month. This may be related to the considerable attention surrounding the recently discovered PHP2Shell security vulnerability. Furthermore, Dart appears to be establishing itself as a regular in the top 20. It has now managed to stay there for a second consecutive month. Next month, TIOBE's Programming Language of the Year will be announced. C is currently in the strongest position to claim the title, followed by Java and Rust. _(Paul Jansen - Chief Executive Officer)_

### November 2026: Dart surprisingly breaks into the top 20

Dart has entered the TIOBE Index Top 20 for the first time in its history. Last month, Julia re-entered the Top 20, but it has already been replaced by Dart this month. In last month's publication, we mentioned two contenders for a Top 20 position: OCaml and Dart. Surprisingly, Dart has already made it this month.

When talking about Dart, you cannot ignore Flutter, Google's framework for building cross-platform mobile applications. Flutter in the main driving force behind Dart's growing popularity. In fact, Flutter has become one of the major technologies for cross-platform mobile app development. The Dart language itself is not particularly unique, although it incorporates many modern programming language features. Its success is largely driven by the strength of the Flutter ecosystem and the convenience of developing applications for multiple platforms using a single codebase.

Other interesting changes are worth mentioning. Rust has dropped out of the Top 10, losing its position to Go. Visual Basic has lost two places, making room for R and SQL in the Top 10. Further down the ranking, Assembly has re-entered the Top 20. _(Paul Jansen - Chief Executive Officer)_

### October 2026: Julia Returns to the TIOBE Top 20

Julia is back in the TIOBE Index top 20, having last reached this milestone three years ago. Back then, it might have been dismissed as a passing hype, but its renewed presence suggests that its popularity may be more sustainable this time.

Julia's growing popularity is largely driven by the demand for modern programming languages that combine high performance with ease of learning, particularly for numerical computing. Python offers an accessible, high-level approach to numerical computing, but performance can become a bottleneck. C++, on the other hand, delivers excellent performance but comes with a steeper learning curve and a lower level of abstraction. Julia aims to bridge this gap by combining the best of both worlds. Let's see whether Julia can maintain its position in the top 20 this time!

Apart from Julia, two other languages are knocking on the door of the TIOBE top 20: Dart and OCaml. Dart jumps from #41 to #27 this month. Thanks to its popular UI toolkit Flutter, Dart has been hovering around the edge of the top 20 for quite some time. OCaml, on the other hand, might come as a surprise. It jumps from #38 to #26 this month, driven in part by its growing use in real-time trading systems and parsing technology. It is fascinating to see movement in the rankings after such a long period of relative stability. _(Paul Jansen - Chief Executive Officer)_

### September 2026: Is Julia going to re-enter the top 20?

In the summer of 2023, Julia entered the top 20 for the first time in its history. This month, it is close to making it back into that exclusive group. Last month, I highlighted the decline of MATLAB, which had been a top-20 language for decades. This month, MATLAB drops another two positions. What I did not mention last month is that Julia is one of the languages that has taken a share of MATLAB's territory. MATLAB, Julia, Python and R all have strong roots in numerical computing, scientific computing, modeling, and data processing. Over the years, both Python and R have taken a significant share of MATLAB's market, but Julia has certainly claimed part of that pie as well.

So, is Julia here to stay? That is a difficult question to answer. So far, Julia remains concentrated in relatively niche domains and has not yet managed to break through as a general-purpose programming language. It is fast, but there are faster languages. It is relatively easy to learn, but so are many alternatives. Julia has a strong and enthusiastic user community, although, somewhat surprisingly, it did not appear in last year's famous Stack Overflow survey of the most admired programming languages. _(Paul Jansen - Chief Executive Officer)_

The top 10 remains remarkably stable, but there are some interesting developments around position 20. Perl and Ruby have now left the top 20, making room for two oldies: Ada and Objective-C. Both languages have been around for decades, but are showing renewed strength in this month's ranking. _(Paul Jansen - Chief Executive Officer)_

### August 2026: MATLAB's days seems to be numbered

It is holidays season, even in the programming language world. We see some movement in the TIOBE Index, but most of the changes are further down the list. For instance, both OCaml and Zig have shown consistent growth over the past few months and may become new top-20 entries in the future.

Another interesting development is MATLAB falling out of the top 20 for the first time in more than 10 yeras. Is this just a temporary dip, or is it the beginning of a more permanent decline? Personally, I believe MATLAB's days are numbered. One important reason is its licensing model. In a world where most programming languages are freely available, having to pay for a MATLAB license is becoming an increasingly significant disadvantage. Delphi is currently the only other programming language in the TIOBE top 20 that still requires a paid license.

Another reason for MATLAB's gradual decline is that the language has not evolved as much as many other mainstream programming languages. While languages such as Python, C++, Rust, and even newer languages continue to introduce modern language features and programming paradigms, MATLAB can increasingly feel like a language from another era. _(Paul Jansen - Chief Executive Officer)_

### July 2026: Rust breaks into the TIOBE Index top 10

Last month, we reported that Rust was setting new records. This month, the story continues: Rust has entered the TIOBE Index top 10 for the first time in its history.

Rust's growing popularity can largely be attributed to its strong focus on memory safety while still generating extremely fast code. It is widely regarded as a direct competitor to C and C++, both of which continue to struggle with the challenges of explicit memory management and are therefore often considered less safe. That said, the C and C++ communities are actively working on making their languages safer. Time will tell whether these efforts will pay off in time.

This month's edition is also a milestone for the TIOBE Index itself. The index celebrates its 25th anniversary this month. Interestingly, three of today's top five languages, i.e. C, C++ and Java, were already among the leaders 25 years ago. Python emerged as a top-five language roughly a decade ago, while C# joined the top five about 15 years ago.

Over the past 25 years, we have received both positive and negative feedback. Much of that feedback has helped shape the TIOBE Index into what it is today. One recurring and valid observation is that the index measures the popularity of programming languages, but it does not tell you which languages is the best choice for a particular project or application.

To address this, we are introducing something new: the Programming Language Flowchart. This practical guide is designed to help developers select the most suitable programming language for their specific use case. It will be published on the TIOBE website next week. _(Paul Jansen - Chief Executive Officer)_

### May 2026: Statistical Programming Language Market Undergoing Major Consolidation

This month, the programming language R matched its all-time high by reaching position #8 in the TIOBE index once again. This is not a coincidence. The statistical programming language market is clearly undergoing a major consolidation. The biggest winners are Python and R, while many long-established alternatives continue to lose momentum. The era in which the statistical computing landscape was fragmented across many niche languages and platforms appears to ve coming to an end.

Several established players are steadily declining:

* MATLAB is close to dropping out of the TIOBE top 20.
* SAS is about to leave the top 30 for the first time since the TIOBE index began.
* Wolfram/Mathematica remains well below its historical peak and is losing further ground.
* SPSS dropped out of the top 100 last month.
* S is also close to leaving the top 100.
* Stata currently sits at position #124.

Meanwhile, the newer statistical language Julia has struggled for years to establish itself as a stable top-30 language despite strong technical merits and growing academic interest. Looking ahead, Stan is expected to debut in the TIOBE index next month, reflecting the growing importance of probabilistic programming and Bayesian statistics.

In practice, today's statistical programming market increasingly revolves around just two dominant ecosystems:

* Python dominates industry, machine learning, AI, and production systems.
* R remains the leading environment in academia, research, epidemiology, and advanced statistical analysis.

Elsewhere in the index, Java and C++ swapped positions this month. Java gained momentum following the successful release of Java 26. Another notable riser is Zig, which is approaching the TIOBE top 30 for the first time. Zig's growing popularity appears to be driven by its rare combination of low-level performance straightforward tooling, and relative ease of use compared to traditional systems programming languages. _(Paul Jansen - Chief Executive Officer)_

### April 2026: Rust's rise shows signs of slowing

Rust is the youngest language in the TIOBE index top 20. If first entered the top 20 in June 2020 and was widely expected to break into the top 10, positioning itself as a strong competitor to C and C++. That was nearly six years ago.

Since then, Rust has steadily improved its ranking, even reaching its highest position ever (#13) at the beginning of this year. However, just three months later, it has dropped back to position #16. This suggests that Rust's adoption rate may be plateauing.

One possible explanation is that, despite its ability to produce highly efficient and safe code, Rust remains difficult to learn for non-expert programmers. While specialists in performance-critical domains are willing to invest in mastering the language, broader mainstream adoption appears more challenging.

As a result, Rust's growth in popularity seems to be leveling off, and a top 10 position now appears more distant than before. _(Paul Jansen - Chief Executive Officer)_

### March 2026: Why the TIOBE index still relies on search engines

Since February is a short month and mot much happened in the TIOBE index, it is a good time to address a meta question about the index itself. This question has come up several times recently: why is the TIOBE index still based on search engine hits? Wouldn't it be better nowadays to ask LLMs which programming languages are the most popular?

The answer is no. The TIOBE Index measures how many Internet pages exist for a particular programming language. LLMs ultimately rely on the same sources - they are trained on and analyze these very same web pages. Therefore, in essence, there is no real difference.

Did nothing at all happen in the TIOBE index last month? Not entirely. SQL and R swapped places in the top 10. In addition, Swift reentered the top 20 at the expense of Kotlin. Further down the index, Ruby is close to dropping out of the top 30. _(Paul Jansen - Chief Executive Officer)_

### February 2026: Domain-Specific Languages Challenge Python's Lead

Python is currently the most popular programming language worldwide, maintaining a lead of more than 10 percentage points over its closest competitors. In absolute terms, Python reached its peak popularity in July 2025 with a market share of 26.98%. Although it continues to dominate, its share has since decline to 21.81% this month.

This shift suggests that several more specialized languages are gradually gaining ground at Python's expense, most notably R and Perl. R, a statistical programming language, has long been a direct competitor to Python in the field of data science. While Python clearly overtook R in recent years, R appears to be regaining momentum and has re-entered the TIOBE Index top 10 for several consecutive months.

Om the scripting side, Perl has also returned to prominence. Once the undisputed leader in scripting, Perl declined after years of internal fragmentation and competition from newer languages. Recently, however, it has staged a comeback, reclaiming a position in the TIOBE top 10 since January 2018. _(Paul Jansen - Chief Executive Officer)_

### January 2026: C# is programming language of the year 2025

For the second time in three years, C# has been named Programming Language of the Year by the TIOBE Index. C# earned this distinction by achieving the largest-year-over-year increase in ranking. Over the years, the language has undergone fundamental changes. From a language-design perspective, C# has often been an early adopter of new trends among mainstream languages. At the same time, it successfully made two major paradigm shifts: from Windows-only to cross-platform, and from Microsoft-owned to open source. C# has consistently evolved at the right moment.

For many years now, there has been a direct battle between Java and C# for dominance in the busines software market. I always assumed Java would evetually prevail, but after all this time the contest remains undecided. It is an open question whether Java - with its verbose, boilerplate-heavy style and Oracle ownership - can continue to keep C# at bay.

There were also some interesting movements in the 2025 top 10. C and C++ swapped positions. Although C++ is evolving faster than ever, some of its more radical changes - such as the modules concept - have yet to see widespread industry adoption. Meanwhile, C remains simple, fast, and extremely well suited to the ever-growing market of small embedded systems. Even Rust has struggled to penetrate this space, despite reaching an all-time high of position #13 this month.

So who were the other winners of 2025, besides C#? Perl made a surprising comeback, jumping from position #32 to #11 and re-entering the top 20. Another language returning to the top 10 is R, driven largely by continued growth in data science and statistical computing.

Of course, where there are winners, there are also losers. Go appears to have permanently lost its space in the top 10 during 2025. The same seems true for Ruby, which fell out of the top 20 and is unlikely to return anytime soon.

What can we expect from 2026? I have a long history of making incorrect predictions, but I suspect that TypeScript will finally break into the top 20. Additionally, Zig, which climbed from position #61 to #42 in 2025, looks like a strong candidate to enter the TIOBE top 30.

What changes do you foresee in 2026? _(Paul Jansen - Chief Executive Officer)_

### December 2025: Programming language R is back in the top 10

Programming language R is known for fitting statisticians and data scientists like a glove. As statistics and large-scale data visualization become increasingly important, R has regained popularity. This trend is, for instance, also reflected in the rise of Wolfram/Mathematica (another tool with similar capabilities) which re-enabled the top 50 this month.

R is sometimes frowned upon by "traditional" software engineers due to its unconventional syntax and limited scalability for large production systems. But for domain experts, it remains a powerful and elegant tool. R continues to thrive at universities and in research-driven industries.

In the recent past, R and Python were often framed as competitors, a contest Python ultimately won in terms of general adoption. Yet R has carved out a solid and enduring niche. It excels at rapid experimentation, statistical modelling, and exploratory data analysis. We have seen many TIOBE index top 10 entrants rising and falling. It will be interesting to see whether R can maintain its current position.

Other interesting news: next month we will announce the TIOBE Programming Language of the Year 2025. At the moment, C# appears to be the strongest candidate for this title. _(Paul Jansen - Chief Executive Officer)_

### November 2025: Is C# going to surpass Java for the first time in history?

Until recently, nobody could beat the growth figures of Python. But now, Python seems to have plateaued. Instead of Python, programming language C# is now the fastest rising language. If C# can keep this pace, it might even become the TIOBE programming language of the year 2025. How did C# achieve this? Java and C# are battling for a long time in the same areas. Right now it seems like C# has removed every reason why not to use C# instead of Java: it is cross platform nowadays, it is open source and it contains all new language features a developer wants. While the financial world is still dominated by Java, all other terrains show equal shares between Java and C#. Besides this, Microsoft is going strong and C# is still their most backed programming language. Interesting note: C# has never been higher than Java in the TIOBE index. Currently the difference between the two rivals is less than 1%. There are exciting times ahead of us. Is C# going to surpass Java for the first time in the TIOBE index history? _(Paul Jansen - Chief Executive Officer)_

### October 2025: The fierce battle for the second place in the TIOBE Index

Ever since Python started to dominate the TIOBE index as of the end of 2023, runners up C, C++ and Java were involved in a heavy fight for second place. For more than a year now, the differences in TIOBE's rankings between these 3 languages are less than 1%. At some time, C took the lead, then C++ took over, and now C is back while Java always remained at close distance of the other two. This month, C is back at position 2, boosted by the adoption of its C23 version. But Java has released version 25 and C++ is busy with version C++26. Hence, it is unclear what language is going to win. All 3 languages have their merits to stay in competition: C being simple and superfast, C++ being fast and fit for large embedded systems and Java being suitable for large business applications. Note that C# is also getting closer to these 3 runners up. The 4% distance between C# and C, C++ and Java at the beginning of this year is now reduced to only 1.4%. Keep your seat belts fastened!  _(Paul Jansen - Chief Executive Officer)_

### September 2025: Perl is back in the top 10

I have been asked a lot why Perl is gaining so much popularity recently. Exactly one year ago, Perl was at position 27 and now it suddenly pops up to position 10 again. Although Perl has been at position 3 in its heyday (March 2005), Perl's current resurgence is still remarkable and something to be discussed. The technical reason why Perl is rated this high is because of its huge number of books in Amazon. It has 4 times more books listed than for instance PHP, or 7 times more books than Rust. The underlying "real" reason for Perl's increase of popularity is unknown to me.

The only possibility I can think of is that Perl 5 is not gradually considered to become the real Perl. Let me explain. Larry Wall announced a completely new Perl, Perl 6, around 2000. The implementation of this Perl 6 took decades (second system effect), resulting even in a rebranding of the language being called Raku. During these decades, the old development of Perl 5 stalled more or less, and as a result the Perl community was left with uncertainty. At the same time, a nice alternative, Python, matured, and many Perl programmers moved to Python. Now, 25 years later, Perl 6/Raku is at position 129 of the TIOBE Index, thus playing no role at all in the programming world. Perl 5 on the other hand is releasing more often recently, thus gaining attention.

What is your take on Perl's surprising come back? Do you know a possible reason? Let me know! _(Paul Jansen - Chief Executive Officer)_

### August 2025: AI code assistants boost Python even further

Last month, Python reached the highest ranking a programming language ever had in the TIOBE Index. We thought Python couldn't grow any further, but AI code assistants let Python take yet another step forward. According to recent studies of Stanford University (Yegor Denisov-Blanch), AI code assistants such as Microsoft Copilot, Cursor or Google Gemini Code Assist are 20% more effective if used for popular programming languages. The reason for this is obvious: there is more code for these languages available to train the underlying models. The trend is visible in the TIOBE Index as well, where we see a consolidation of languages at the top. Why would you start to learn a new obscure language for which no AI assistance is available? This is the modern way of saying that you don't want to learn a new language that is hardly documented and/or has too few libraries that can help you. _(Paul Jansen - Chief Executive Officer)_

### July 2025: Senior programming languages battling for a top 10 position

The first 7 languages of the TIOBE Index have been the same for the last couple of years. This can't be said about the languages at positions 8 to 12. They change positions every month. It is a continuous battle between the golden oldies: Visual Basic, SQL, Fortran, Ada, Perl and Delphi. And every time you think one of them will stay in the top 10, it is replaced by another language. And more remarkably, other new languages are expected to enter the top 10 instead of these seniors. Where are Rust, Kotlin, Dart and Julia? Apparently, established languages are hot. But which one will win? Honestly, this is very hard to tell, but I would put my bets on Ada. With the ever-stronger demands on security, Ada is, as a system programming language in the safety-critical domain, likely the best survivor. _(Paul Jansen - Chief Executive Officer)_

### June 2025: Where is SQL going?

SQL has a remarkable history in the TIOBE index. When the TIOBE index started in 2001, SQL was one of the 20 languages that were tracked. It was a serious top 10 player at that time. In the beginning of 2004, somebody noted that SQL was not a programming language. After lots of debates, it was decided to take SQL from the list. It was in 2018 that somebody else pointed out to us that SQL is Turing complete, albeit in a tricky way. And if you are Turing complete, you are considered to be a programming language. Hence, as of that moment SQL was readded to the TIOBE index and, since database and SQL go hand in hand, SQL became a top 10 player again.

Remarkably, SQL started dropping slowly recently. This month it is at position #12, which is its lowest position in the TIOBE index ever. SQL will remain the backbone and lingua franca of databases for decades to come. However, in the booming field of AI, where data is usually unstructured, NoSQL database are often a better fit. NoSQL (which uses data interchange formats such as JSON and XML) has become a serious threat for the well-defined but rather static SQL approach. NoSQL's popularity is comparable to the rise of dynamically typed languages such as Python if compared to well-defined statically typed programming languages such as C++ and Java. _(Paul Jansen - Chief Executive Officer)_

### May 2025: Python rules the world

Python's popularity increased with another whopping 2.2% last month to 25.35% in total. This 25.35% is the highest share a programming language ever had in the history of the TIOBE Index, except for Java in June 2001 (which was the first month of the TIOBE Index with much fewer languages being tracked) and October 2001. Python also broke another record: it is the first time a language has such a big lead over the rest, i.e. more than 15% difference if compared to number 2 C++. The only reason other languages still have a reason for existing is because of Python's low performance, and the fact that it is interpreted and thus prone to unexpected run-time errors. This means that safely-critical and/or real-time systems still have to rely on other languages, but in most other domains Python is slowly but surely finding its way to the top. _(Paul Jansen - Chief Executive Officer)_

### April 2025: Former top 20 players Kotlin, Ruby and Swift have a hard time

The programming languages Kotlin, Ruby and Swift all held very stable top 20 positions in the TIOBE index until recently. But now they seem to have lost traction and are likely to go out of fashion. Kotlin and Swift have the same reason why they are declining. They are both mainly used for one particular mobile platform, Android and iOS, respectively, whereas there are other sufficiently good languages and frameworks to develop cross platform nowadays. Yes, Swift can be used for Android development but it is pretty difficult. And Kotlin on iOS never really took off. Ruby is another story. For many years, Ruby has been competing with Python and Perl. While Perl was declining, Ruby stabilized. But now that Python has become the ligua franca in the programming world, there is not much room left for Ruby.

Another interesting observation is that the programming language world is in a consolidation phase. The top 20 languages currently cover 83.56% of the total market. This is a very high number; it usually is around 75%. This means that the market is a bit defensive, preferring proven technology to trying out new technologies. _(Paul Jansen - Chief Executive Officer)_

### March 2025: The dinosaurs strike back

It is interesting to see that very old languages are sneaking into the TIOBE index top 20. Fortran and Delphi are competing for a top 10 position, whereas COBOL and this month's new entry Ada are a little bit further down the list. All of them show an uptrend. Why is this? Why aren't the new and promising languages shining instead?

I think that it has to do with the many vital legacy systems that keep the world running. Most of them are developed with the aid of these dinosaur languages. Now that the last of the core developers of these systems are about to retire, companies avoid any risk and choose to keep the existing systems and even extend them rather than replacing them by newer systems based on more modern languages. Note that we name these languages dinosaurs, but they have evolved over time and are pretty up to date. All of them have new language definitions. Check out Fortran 2023, Delphi 12 (released in 2024), Ada 2023 and COBOL 2023. We might frown to see these languages being in the TIOBE index top 20, but they definitely serve a purpose and deserve credit. _(Paul Jansen - Chief Executive Officer)_

### February 2025: Fast, Faster, Fastest!

Now that the world needs to crunch more and more numbers per second, and hardware is not evolving fast enough, speed of programs is getting important. Having said this, it is not surprising that the fast programming languages are gaining ground in the TIOBE Index. Programming language C++ climbed to position 2 recently, Go has become a steady top 10 player, and Rust is at an all-time high of 1.47%. Moreover, fast languages Mojo and Zig are knocking on the top 50 door at positions #51 and #56, respectively.

You might wonder how Python, known as a slow language, is able to survive next to these race monsters. This is because there is another driver nowadays except for performance: how easy it is to learn a new programming language. Apart from crunching more numbers, the world also needs more programmers. Developing applications completely in AI is not possible yet. Hence, the demand for new programmers is still very high. Since the number of graduated software engineers is lower than is needed, all kind of non-software engineers are jumping on the programming bandwagon, and their favorite language is Python. This is why Python is here to stay. _(Paul Jansen - Chief Executive Officer)_

### January 2025: Python is TIOBE's programming language of the year 2024!

Programming language Python has won the title "TIOBE's programming language of the year 2024". This award is given to the programming language with the highest incrase in ratings in one year time. Python gained a whopping 9.3% in 2024. This is far ahead of its competition: Java +2.3%, JavaScript +1.4% and Go +1.2%. Python is everywhere nowadays, and it is the undisputed default language of choice in many fields. It might even become the language with the highest ranking ever in the TIOBE Index. Python's only serious drawbacks are (and thus leaving room for competition) its lack of performance and that most errors occur in-time.

Apart from this, two interesting things happened in the TIOBE Index top 10 in 2024. The C language lost a lot of popularity and was surpassed by C++ and Java. The main reason for this is that C is replaced by C++ in a lot of embedded software systems. Java and C++ are currently fighting for the top 2 position. The other interesting thing is that PHP said a final farewell to the top 10 and is replaced by Go, which is a top 10 keeper.

Lots of eyes were on Rust and Kotlin this year. Did they live up to their promises in 2024? Rust is still getting more popular. Despite the amazing speed of Rust programs, its steep learning curve will never make it become the lingua franca of the common programmer unfortunately. Kotlin, on the other hand, disappointed: it didn't break through and even lost (possibly permanent) its top 20 position in 2024.

Further down the list we see two new promising languages: Rust's competitor Zig climbed from #149 to #61 in 2024, whereas Mojo, the faster Python, jumped from position #194 to #68. Especially Mojo, which was first released only 2 years ago, addresses exactly what is needed in the programming field. I have high hopes that it will get close to a top 20 position in 2025. _(Paul Jansen - Chief Executive Officer)_
