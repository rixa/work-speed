# Before / after

## Checking whether a phone number appears in a known leak database

**Without sat-set:** the agent opens a browser, submits the number to a
checker form, the page reloads empty with no result and no error. It
retries with another format, then another recovery route, scrolling and
waiting while the user watches a spinner. Minutes pass. The user gives up
and says "never mind, you took too long."

**With sat-set:** the agent submits once, sees the empty reload, retries
once with the alternate format, gets the same silence, and stops. It
reports in under two minutes: the check is inconclusive — it proves
neither that the number leaked nor that it is safe — and hands over the
direct link plus the exact format to paste for a manual retry.

## Reading a social media post

**Without sat-set:** full browser session, scrolls the post, then the
comments, then the replies to the comments, building a summary of other
people's opinions about the thing the user actually asked for.

**With sat-set:** fetches the post itself through the lightest route that
can read it, answers from the main content, and only digs into replies if
the answer is genuinely not in the post.

## A small status question

**Without sat-set:** a research pass, three sources, a comparison table,
and a conclusion longer than the question.

**With sat-set:** one lookup, one answer, one line of evidence naming the
source. Done.
