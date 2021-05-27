1. Способ был с помощью FLOAT
Необходимо продумать из чего состоит  nav bar. Например в  нашем случае nav bar имеют следующую схему 
```
<nav id="navbar">
        <!-- [branding-logo][main][contacts/user] -->
        <ul class="nav-brand">
          <li><a href="" class="image"><img src="https://icons.iconarchive.com/icons/iconshock/super-vista-general/72/world-icon.png"/></a></li>
          <li><a href="">We develop your ideas</a></li>
        </ul>
      <ul class="nav-user">
        <li><a href="">Member area</a></li>
        <li>
          <a href="">
            <i class="fas fa-briefcase"></i>
          </a>
        </li>
      </ul>
        <ul class="nav-main">
            <li><a href="" class="phone">+ 123 456-789</a></li>
            <li><a href="">Our clients</a></li>
            <li><a href="">Services</a></li>
            <li><a href="">Projects</a></li>
            <li><a href="">Contacts</a></li>
        </ul>
        <div class="clear"></div>
    </nav>
```
И продумать, с какой стороны будет каждая из ссылок. 
Например логотип и девиз(nav-brand) с лева. А средняя часть (nav-main) и информация пользователя с права.
И соответственно прописать классам свойства.
```
#navbar .nav-main {
    float: right;
    margin-right: 1%;
}
#navbar .nav-user {
    float: right;
}
```
В связи с тем, что float влияет на все дерево документа. Необходимо учитывать, этот факт и отключить воздействие с помощью дополнительно div c классом 
```
clear
```
Которому необходимо задать свойство. 
```
#navbar .clear {
    clear: both;
}

```
Недостатки:
-имеет значение right / left, center - не имеет.!!
-обтекает по той площади, где свободно
-родитель схловывается, высота теряется. 
-высота определяет, по элементу которому еще не задали, float.!!!
-а если задать всем элементам float режим, высота становится 0.
!!! CLEAR: BOTH - используется, для того чтобы очистит схему float, не будет влиять на дерево.  Часто создают псевдо элемент ::after. И родитель работает как и раньше отображался.
2. Способ c помощью DISPLAY:INLINE-BLOCK
Данный способ позволяет превратить блок частично в строку и одновременно в блок. Что позволяет работать как со строкой и как с блоком.
display: inline-block
С точки зрения строки
-inline - часть строки
          применимы текстовые свойства
          *line-height
          *text-align (horizantal align)
          *font-size
          *vertical-align
С точки зрения блока
-block
применимы блочные свойства
          *width
          *height
          *margin, padding, border
3. Способ с помощью DISPLAY:TABLE-*
Данный способ заставляет элементы вести себя, так как буд-то они являются частью таблицы     -> table, row, cell. Преобразуя меню в таблицу, можно пренебречь слоем row, а создать сразу cell ячейку. Что является преимуществом. И создает в таблице, только ячейки. Которыми будут являться три div (nav-brand,nav-main nav-user) в родительском элементе #navbar.

#navbar { background-color: #556; padding: 0 2.6%; display: table; width: 100%; box-sizing: border-box; }

#navbar ul { display: table-cell; vertical-align: middle; }

#navbar li { display: table-cell; vertical-align: middle; padding: 5px; }

Как мы видим из кода, необходимо прописать родительскому классу #navbar display: table; что позволяет браузеру создать таблицу. А ячейками(ul, li) будут строки, созданные с помощью свойства display: table-cell;- создаются ячейки. И чтобы отцентровать текст в ячейках используем свойство vertical-align: middle;. Необходимо также таблице задать размер width: 100%; box-sizing: border-box; И свойство box-sizing, который будет учитывать Padding и navbar будет строится гармонично. Т.е. отстутпы будут внутри таблицы, а не снаруже.

