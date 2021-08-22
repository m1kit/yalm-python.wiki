# Google Summer of Code 2021 Final Report
**SPDX YALM** authored by @m1kit

## Abstract
Detecting the contents of license documents is a major task for software that automatically analyzes software metadata, such as package managers. OSS licenses can be detected automatically by comparing the license document with templates of major OSS licenses managed by SPDX using a string algorithm. However, typical string comparison algorithms are vulnerable to small additions of malicious wording.

For this reason, SPDX has provided [the guideline](https://spdx.github.io/spdx-spec/appendix-II-license-matching-guidelines-and-templates/) for matching license documents. In addition, several license detection algorithms have been implemented. Among them, [spdx_python_licensematching](https://github.com/spdx/spdx_python_licensematching) aims to faithfully reproduce the guidelines.

I have been working on two major tasks: to improve the existing implementation, and to release it as a library YALM to the world.

## Work Product
### Overview
I implemented a license detection library, YALM, that follows the [SPDX License Matching Guideline](https://spdx.github.io/spdx-spec/appendix-II-license-matching-guidelines-and-templates/) as much as possible.
YALM determines the SPDX License Identifier that matches a given license document([example](https://github.com/m1kit/super-fantastic-lib/blob/main/LICENSE)) based on the guideline and SPDX license templates.

To achieve this, YALM first normalizes small shifts in notation in the document.
Then, it transpiles the license templates maintained by SPDX into regular expressions and checks if they match the normalized document by using an existing regular expression engine.
Given a document, license detection can be achieved by comparing it with a large number of license templates to see if they match.

![two_step_testing](gsoc-final-report/regex-test.png)

### Usage
First of all, you need to install YALM.
```
pip install yalm
```

Then, you can detect the license of your file like:
```python
import yalm.licenses
with open('path/to/file') as f:
  result = yalm.licenses.detect_license(f.read())
  print(result.template.name)
```

(Note that the API above may be subject to change.)


## Technical Implementation
### Terregex
[terregex](https://github.com/m1kit/terregex) is a library I developed to transform a regex pattern. I developed it because YALM uses a regular expression engine as the backbone of its algorithms, and in some situation, we need to convert a pattern according to some rules.

For example, even if you want to convert all alphabets in a pattern to lowercase, you need to keep classes such as `\W` in uppercase. terregex can take such semantic differences into account.

Repo: [m1kit/terregex](https://github.com/m1kit/terregex)

### Structured Normalization
In order to prevent false positives due to small notational shifts, YALM normalizes documents and templates according to specific rules. SPDX license template (like [this](https://github.com/spdx/license-list-data/blob/master/template/MIT.template.txt)) has expressions to show which part of the license template is replacable and which part is omitable. 
In the past, all those expressions were converted to regular expressions and then normalized.
However, those expressions should be subjected to a different normalization process.
So YALM normalizes them first and then converts them into regular expressions.

PR: [#18](https://github.com/m1kit/yalm-python/pull/18)

### Words-bag Pre-filtering
Regular expression testing is accurate but slow. To reduce inference time, I introduced word-based testing. By using license templates, we can extract essential words and we can quickly determine a document contains these words or not.

![two_step_testing](gsoc-final-report/two-steps-testing.png)

PR: [#18](https://github.com/m1kit/yalm-python/pull/18)

### Random Testcases
SPDX manages hundreds of different licenses, and the number is growing daily. Since it is difficult to manually set up test cases for all of these licenses, I generated random license documents from license templates as test cases.

PR: [#22](https://github.com/m1kit/yalm-python/pull/22)

### YALM Resources
YALM uses a variety of resources, including license templates. These resources are updated from time to time, so they need to be regenerated. However, regenerating them at runtime leads to unnecessary overhead. In order to solve this problem, I have developed a framework for managing various resources.

We have resources listed below at [m1kit/yalm-resources](https://github.com/m1kit/yalm-resources) and they are updated periodically.

- License List
- Templates
- Real Samples for Testing
- Generated Samples for Testing
- Pre-transplied Regex
- Pre-extracted Word-set
- `equivalentwords.txt`
- `expected-duplicates.json`

By keeping these resources separated, we can use them when we port this library to another language.

![two_step_testing](gsoc-final-report/resources.png)

Repo: [m1kit/yalm-resources](https://github.com/m1kit/yalm-resources)

### Publish on PyPI
I released an alpha version of this library on [PyPI](https://pypi.org/project/yalm/).
Now we can install this library like this:

```
pip install yalm
```

### Timeout / Multiprocessing
Due to catastrophic backtracking, sometimes regex engine hung up. To prevent ReDoS I introduced timeout mechanism.
Additionally, I added support for multiprocessing.

PR: [#28](https://github.com/m1kit/yalm-python/pull/28)

### Misc
- [#6](https://github.com/m1kit/yalm-python/pull/6): refactoring
- [#25](https://github.com/m1kit/yalm-python/pull/25): minor accuracy improvement
- [#29](https://github.com/m1kit/yalm-python/pull/29): minor performance improvement

## Future Work
I was not able to implement all of the proposed features. However, I'd like to continue to develop these after the program.

### API Finalization & Documentation
The APIs are an important part of the library, and I would like to finalize it after discussion with the community. Also, the APIs should be documented well and published on readthedocs.

### Accuracy Improvement
According to the integration tests, some test cases are failing. These are due to multiple factors, and the following causes have been identified (but not fixed yet).

- Too unusual random cases ([#30](https://github.com/m1kit/yalm-python/issues/30))
- Consider expected duplicates([#31](https://github.com/m1kit/yalm-python/issues/31))
- Better regex normalization
  - Consider equivalent words([#32](https://github.com/m1kit/yalm-python/issues/32))
  - Better symbol handling([#33](https://github.com/m1kit/yalm-python/issues/33))


### Differences Extraction
Currently, when an unexpected mismatch occurs, it is not possible to indicate which part of the document caused the mismatch.
There are many existing implementations, such as [difflib](https://docs.python.org/3/library/difflib.html), that show the differences between documents. However, in YALM's normalized documents, all newlines are removed, and in many cases the differences are meaningless.

We need de-normalizer, which restores newlines from normalized documents, to make differences clear.

### Better Testing
At this time, only the coupling tests for the license classification API have been performed.
In the future, we need to add some unit tests.

### Merge into SPDX libraries
Existing tools in SPDX do not perform regular expression-based license detection like YALM.
It would be nice to be able to replace the existing tools with YALM in the future.

### Porting
The package management system, one of the expected use cases of this library, has been implemented in a number of languages. In the future, I hope to provide SPDX YALM in languages such as Java and Ruby.

## Acknowledgements
First of all, I would like to thank @anshuldutt21 san for creating the first code base. The idea of transpiling the templates into regular expressions to follow the guidelines was his, and his implementation was very well thought out. This project won't be like this without his efforts.

Also, this project would not have been possible without the mentoring of @goneall san. The SPDX community has been working on the problem of license matching for many years, and they have knowledge about issues and solutions that I did not know. They were kind enough to provide me with relevant knowledge as the situation required.

Finally, I would like to thank members of the community for discussing with me and the GSoC for giving me this great opportunity.

## References
- [GSoC Official Site](https://summerofcode.withgoogle.com/projects/#5880555033329664)
- [YALM Python GitHub](https://github.com/m1kit/yalm-python)
- [YALM Resources GitHub](https://github.com/m1kit/yalm-resources)
- [PyPI Project Page](https://pypi.org/project/yalm/)
- [Original Proposal](https://docs.google.com/document/d/1JQQomB5NAMym-AVuCZEPzh2MSCRT78RBjeH-MnA_W-w/edit?usp=sharing)
- [SPDX License Matching Guideline](https://spdx.github.io/spdx-spec/appendix-II-license-matching-guidelines-and-templates/)
- [Discussion Forum](https://github.com/m1kit/yalm-python/discussions)
- [Task Kanban](https://github.com/m1kit/license-matcher-python/projects/1)
