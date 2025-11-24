In yor custom item class:

```java
public class ExampleItem extends Item {
    ...
    @Override
    public Text getName(ItemStack stack) {
        return NameStyleHelper.{The Wanted Style Tem}
    }
    ...
}
```

***

The current styles are:
```java
NameStyleHelper.coloredName({translationKey}, {textColor});
NameStyleHelper.styledColoredName({translationKey}, {textColor}, {italic}, {bold}, {obfuscated}, {strikeThrough}, {underLine});
NameStyleHelper.styledColoredNameWithFont({translationKey}, {textColor}, {italic}, {bold}, {obfuscated}, {strikeThrough}, {underLine}, {Identifier for font});
```