# Class Diagram

![Brick](https://raw.githubusercontent.com/wiki/ywchiao/cocoa/img/class_diagram/basicBricks.png)  
上圖是 Cocoa 基礎類別的 class diagram。  

基本上，Cocoa 的語法積木都是這四種基礎類別的衍生類別：

1. Brick：語法積木的基礎類別 (basis)；Brick 定義了語法積木的***基礎型別***(base type)及𠔏通操作。
    
1. ActionBrick：代表***動作積木***或程式語言裡的陳述/運算式 (statement/expression)的***基礎類別***；
   所有 Cocoa 程式的操作 (opertaion)積木都應該***繼承*** ActionBrick，並實作 (implement) ActionBrick 的
   perform() 方法，以提供一𦤶的程式介面 (api)。

1. BlockBrick：代表***區塊積木***。BlockBrick 本身並無 perform() 的方法，但提供一個***有序串列*** (ordered-list) 來記錄***程式碼區塊***。

1. SensorBrick