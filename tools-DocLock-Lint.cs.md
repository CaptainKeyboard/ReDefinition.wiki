# tools/DocLock/Lint.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs)

## class `DocLock.Finding`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L11)

One thing wrong with a comment: the rule, and what it found.

### field `DocLock.Finding.Rule`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L14)

The rule that found it, and what it found.

### field `DocLock.Finding.Detail`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L15)

(with the comment of the run above)

## class `DocLock.Lint`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L22)

The comment contract (docs/development/writing-code-comments.md) as checks that a machine can make. A
comment says more than the name, is no longer than its element deserves, can be read in one go, tells what
is and not what was, and is English. What it cannot judge -- whether the comment is true, and whether it
helps -- the reviews do (.doclock/review.md).

### constant `DocLock.Lint.MemberWords`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L25)

The most words a comment may have, by the kind of element: a member's, a type's, a file's.

### constant `DocLock.Lint.TypeWords`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L26)

(with the comment of the run above)

### constant `DocLock.Lint.FileWords`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L27)

(with the comment of the run above)

### constant `DocLock.Lint.SentenceWords`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L30)

The longest sentence, in words, and the most breaks of thought (dashes, semicolons) in one comment.

### constant `DocLock.Lint.BreaksOfThought`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L31)

(with the comment of the run above)

### field `DocLock.Lint.History`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L34)

Words that date a comment to an earlier state of the code or put it on a to-do list.

### field `DocLock.Lint.German`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L39)

Common German words that English comments do not hold.

### field `DocLock.Lint.Stop`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L42)

Words that carry no content, left out when a comment is compared with the name it comments.

### method `DocLock.Lint.Check(Element)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L46)

What is wrong with the element's comment; empty where nothing is.

### method `DocLock.Lint.Restates(string,Element)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L87)

Whether nearly every content word of the comment is a word of the element's own name.

### method `DocLock.Lint.Split(string)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L100)

The lower-case words of a text, identifiers split at their capitals and underscores.

### method `DocLock.Lint.Sentences(string)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L108)

The sentences of a flattened comment, split at a full stop before a capital.

### method `DocLock.Lint.Brief(string)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L114)

The first words of a sentence, for the message.

### method `DocLock.Lint.All(IEnumerable<Element>)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L120)

The findings of every documented element, keyed by id, with the fingerprint of the comment they judged.

## class `DocLock.LintBaseline`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L132)

The findings already known and accepted for the comments as they stand: a finding is new when its element's
comment changed since, or the element is new. The baseline shrinks as comments are rewritten.

### field `DocLock.LintBaseline.known`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L135)

Each line: id, rule, fingerprint of the comment.

### field `DocLock.LintBaseline.path`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L136)

(with the comment of the run above)

### constructor `DocLock.LintBaseline.LintBaseline(string)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L139)

Reads the baseline file of the repository, if there is one.

### method `DocLock.LintBaseline.Key(Element,Finding)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L148)

The key a finding is known by.

### method `DocLock.LintBaseline.Knows(Element,Finding)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L154)

Whether the finding was accepted for this comment.

### method `DocLock.LintBaseline.Write(string,List<(Elementelement,Findingfinding)>)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lint.cs#L160)

Writes the baseline as the findings of the elements as they stand now.

