# The idea of "flow"

[Specs of Apple's Swift](https://developer.apple.com/library/prerelease/ios/documentation/Swift/Conceptual/Swift_Programming_Language/zzSummaryOfTheGrammar.html) are based on the legacy grammar structure like C or C++.

This structure equates many grammars which has completely different syntax. It may friendly to the people who are using C family language.
But macro grammar like "statement" or "expression" forces the AST to use meaningless abstraction. This kind of abstraction is only needed to wrap up an AST nodes.
There's no meaning, and because of this fact, compiler implementer cannot equate grammars by its meaning.

So TreeSwift proposes the new angle of Swift syntax. The idea is based on totally new identification paradigm called "flow".