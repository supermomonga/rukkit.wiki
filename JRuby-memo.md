このページではJRubyの扱い方などの雑多な情報について記述します。


JRubyで完全に分離された実行環境を利用する
------------------------------------------------------------------------------------------------------------------------
ruby側で定義されたモジュールの情報なんかは、org.jruby.Rubyのインスタンス内に格納されている。
実行環境を完全に分離したい場合、org.jruby.embed.ScriptingContainerのインスタンス作成方法に注意する必要がある。

ScriptingContainerのインスタンス時に、org.jruby.embed.LocalContextScopeとorg.jruby.embed.LocalVariableBehaviorを渡すことができるが、
実行環境の分離という点で考えた場合に重要なのはLocalContextScopeである。

LocalContextScopeは以下の要素を持ち、それぞれに特徴がある。

* SINGLETON

    実行中のjvm全体を通して1つの実行環境が共有される。

* SINGLETHREAD

    1つのScriptingContainerが1つの実行環境を持つ。
    CONCURRENTとはruby側の変数の扱い方に違いがある。

* THREADSAFE

    ScriptingContainerの各メソッドを呼び出したスレッドごとに実行環境を持つ。

* CONCURRENT

    1つのScriptingContainerが1つの実行環境を持つ。
    SINGLETHREADとはruby側の変数の扱い方に違いがある。

これらの指定を使い分けることで、実行環境の分離を達成できる。
