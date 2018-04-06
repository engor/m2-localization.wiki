Searching for localization stuff with **on-the-fly** support?  
This is what you need!

Example file with translations:
```
{
    "langs":["ru","en"],
    "default":"en",
    "ru":{
        "app-title":"Пример локализации",
        "button-remove":"Удалить",
        "button-close":"Закрыть",
        "hello-world":"Привет, мир!",
        "switch-lang":"Переключить язык",
        "hint":"Нажмите Enter чтобы переключить язык"
    },
    "en":{
        "app-title":"Localization demo",
        "button-remove":"Remove",
        "button-close":"Close",
        "hello-world":"Hello world!",
        "switch-lang":"Switch lang",
        "hint":"Press Enter to switch lang"
    }
}
```

Usage in code:
```
_value=LocString( "hint" )
Print LocString( "hello-world" )
```

For more complex examples look at `demo-mojox` and `demo-plaintext`.


[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.me/engor/10)
