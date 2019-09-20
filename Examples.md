`$fa_text = tj2fa($tj_text,$convertLatin2Cyrillic,$correctSpell);`

second parameter is used to convert Latin characters like `M,T,C,O,A,B,P,...` to the correct Cyrillic UTF-8 equals, it also converts the incorrect form of Cyrillic characters to the common form of Tajik Cyrillic like: `ў` to `ӯ`

3rd parameter is used to correct Persian Spell for example `تاجیکیستان` to `تاجیکستان` in order to make the converted text a little better (experimental)

***

`tj2fa('тоҷики');`
result ->
`تاجیکی`

***
`tj2fa('xанда');`
result ->
`xنده`

***
`tj2fa('xанда',true);`
result ->
`خنده`

***
`tj2fa('духтари хушрўй');`
result ->
`دُختری خُشرўی`

***
`tj2fa('духтари хушрўй',true);`
result ->
`دُختری خُشروی`