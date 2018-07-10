# Rule based text generation

Although KochMorse is primarily a program to learn the Morse code using the Koch method, it also features several "tutors" to practice the learned code. At the beginning, KochMorse simply contained a list of several hundred *QSOs* that where sampled randomly. This provided some basic means to practice reading *real* QSOs. This method, however, had a serious shortcoming. These QSOs always had the same form and lacked common CW abbreviations used on air. To overcome these issues I decided to implement a relatively powerful rule-based text generation, that allowed me to randomly generate "QSOs". Being a powerful tool to generate random text, I will document the XML rule description here so users may define their own rules to practice particular situations (e.g. generating random call signs).


## Basic file layout

The text generator uses XML to define the rules. All rules (and other definitions or statements) are enclosed inside `<rules>` tags. 

```xml
<?xml version="1.0" ?>

<rules>
  <!-- Define your text generation rules here. -->
</rules>
```

The `<rules>` tag may contain [`<rule>`](#define-rules), [`<load>`](#load-rules), [`<if>`](#conditional-rule), [`<var>`](#variable-definition), [`<opt>`](#optional-text), [`<one-of>`](#list-of-texts), [`<rep>`](#text-repetition), [`<any-letter>`](#random-letters), [`<any-number>`](#random-numbers), [`<bt>`](#prosigns), [`<bk>`](#prosigns), [`<ar>`](#prosigns), [`<sk>`](#prosigns), [`<t>`](#basic-text), [`<p>`](#pause), [`<stop>`](#stop), [`<ref>`](#variable-reference), [`<apply>`](#applying-rules),   

## Load rules

As text generation rules are getting quite complex quickly, it is possible to store rules into a separate file and load them using the `<load>` tag. The load tag can only be used directly within a `<rules>` tag. The `<load>` tag takes a `file` argument specifying a relative or absolute path to a file to load.

```xml
<?xml version="1.0" ?>

<rules>
 <load file="dxcc.xml"/>
</rules>
```

This example loads all rules defined in the `dxcc.xml` file within the same directory.


## Basic text

The simplest element is the basic text element `<t>` it just contains some text to send. That is, the rules
```xml
<?xml version="1.0" ?>

<rules>
 <t>ABC</t>
</rules>
```
will just generate the text `ABC` and nothing else. It is also possible to apply some rules within a text element (see below). For example, the rules
```xml
<?xml version="1.0" ?>

<rules>
 <t>ABC<opt p="0.5">D</t></t>
</rules>
```
will generate `ABC` with an optional `D` appended with 50% chance.

The `<t>` element may contain tags [`<any-letter>`](#random-letters), [`<any-number>`](#random-numbers), `<apply>`, `<ar>`, `<bk>`, `<bt>`, `<if>` , `<one-of>`, `<opt>`, `<p>`, `<ref>`, `<sk>`, `<stop>`.