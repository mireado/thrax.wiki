고정 문법은 MT 디코더가 때때로 사용하는 아주 사소한 추가적 문법입니다. 만약 좋은 규칙이 적용될수 없다면(주요 문법에서의 규칙과 같이), 고정 문법이 두가지 하위 트리를 단형화하기위해서 함께 사용될수 있습니다. 예를 들어서, Hiero와 함께 사용된다면, 고정 문법은 다음과 같습니다:
A glue grammar is a very small additional grammar that an MT decoder sometimes uses. If no good rule can be applied (like a rule from the main grammar), a glue rule can be used to simply put together two subtrees monotonically. For example, for use with Hiero, the glue rules look like this:

`[S] ||| [X,1] ||| [X,1] ||| 기능`

`[S] ||| [S,1] [X,2] ||| [S,1] [X,2] ||| 기능`

`[S] ||| [X,1] ||| [X,1] ||| features`

`[S] ||| [S,1] [X,2] ||| [S,1] [X,2] ||| features`

SAMT와 같이 더욱 복잡한 문법에서는, 더 많은 고정 문법이 있습니다(문법에 각각의 비단말을 위해서 위와 같은 두가지 규칙)
In a more complex grammar like SAMT, there are more glue rules (two rules like the above for each nonterminal present in the grammar).

Thrax는 여러분을 위해 고정 문법을 생성하기 위한 내장 유틸리티를 가지고 있습니다. 위의 예시에서, 목표 기호는 `S`이나, 그러나 만약 여러분이 다른 부호를 원하신다면, [[thrax.conf]]파일에서 `도착-기호` 키를 설정할수 있습니다. 또한 고정규칙 지시자 기능 (conf 파일의 기능키에서 `고정-규칙`), 주요문법에는 0으로 설정하고 고정문법에 각 규칙에는 1로 설정할겁니다. 이는 여러분의 디코더가 고정 규칙을 얼마나 많이 사용하는지 학습하는 걸 도울수 있습니다.
Thrax has a built-in utility to create a glue grammar for you. In the above example, the goal symbol is `S`, but if you want some other symbol, you can set the `goal-symbol` key in your [[thrax.conf]] file. There's also a glue rule indicator feature (`glue-rule` in the features key of the conf file) that will automatically be set to 0 for the main grammar and 1 for each rule in the glue grammar. This can help your decoder learn how much to use glue rules.

고정 문법을 생성하기위해서, 입력하십시오.
To create the glue grammar, type

`$THRAX/scripts/create_glue_grammar.sh <conf file> <grammar >glue.grammar`
`$THRAX/scripts/create_glue_grammar.sh <conf file> <grammar >glue.grammar`

보시다시피, 유틸리티가 stdin에서 주요 문법을 읽고 stdout에 고정 문법을 출력할겁니다.
As you see, the utility reads the main grammar from stdin and prints the glue grammar to stdout.
