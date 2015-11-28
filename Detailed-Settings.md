In order to work with a component necessary to make its initialization. Next, a list of all the possible properties.
## Setting up keyword list
To assign a keyword, you must pass through a method SetKeywordList list of objects Kyword type List \<Keyword>. The signature of the constructor of this class is as follows *Keyword (String lexeme, FontStyle fontStyle)*. Where lixeme this keyword and fontSyle style that will be applied to it in the case of the text. It should be mentioned that the components of pre-formats text format Spannable, asked why the characteristics of the class FontStyle, are identical to those in Spannable. His constructor *FontStyle (int size, String color, String font, boolean bold, boolean italic, boolean underline)*, where size - size of font, color - the color, font - style, bold, italic, boolean - flags, not pipes comments. Thus, it would initiate one component of keyword, you must perform the following code.
```java
keywords.add(new Keyword("mykey", new FontStyle(1, "00FF00", "Arial", false, false, false)));
syntaxEditText.setKeywordList(keywords);
```
##Setting standard tokens
Under typical tokens understood raw text constants and numbers. For each type, there are appropriate methods - setTextStyle, setConstantStyle and setNumberStyle. Each of them takes an object of type FontStyle. You should replace these structures that have default values, so the lack of a definition of one of them, is not critical. The following code shows an example of initialization.
```java
FontStyle numbersStyle = new FontStyle(1, "0000FF", "Arial", false, true, false);
FontStyle constStyle = new FontStyle(1, "FF0000", "Arial", false, false, false);
FontStyle textStyle = new FontStyle(1, "000000", "Arial", false, true, false);

syntaxEditText.setNumbersStyle(numbersStyle);
syntaxEditText.setConstantsStyle(constStyle);
syntaxEditText.setTextStyle(textStyle);
```
## Set text
Text is set in the same way as in a normal EditText
```java
syntaxEditText.setText("public void method(int a);");
```