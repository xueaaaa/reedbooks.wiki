# Русский
_Функция доступна на версии: 0.1.2.0+_

RBTheme (.rbtheme) - файл темы для ReedBooks, представленный zip-архивом с расширением .rbtheme. Состоит из двух файлов:
1. info.json;
1. [_внутреннее_название_].theme.xaml.

## info.json
Файл метаданных темы. Содержит следующие свойства:
1. Name ("name"). Внутреннее название темы, используемое для идентификации файла ресурсов темы.
2. DisplayName ("display"). Отображаемое название в настройках. **Не может быть локализовано**.
3. Author ("author"). Автор темы. Указывается в настройках в скобках после названия темы.

В скобках даны названия json-атрибутов. **Все атрибуты в info.json должны быть заполнены**. Пример правильного оформления info.json файла:
```json
{
    "name": "red.dark",
    "display": "Тёмная (красный, высокий контраст)",
    "author": "ReedBooks"
}
```

## theme.xaml
Это файл ресурсов темы, по факту основной файл в архиве rbtheme.

**Обязательно: название файла должно быть в формате [name(из info.json)].theme.xaml. Иные варианты именования данного файла приложением не рассматриваются.**

> Описание формата для версий до 0.2.0.0. Актуальный формат описан ниже. Со следующим обновлением информация для версий <0.2.0.0 будет удалена.
> Пример оформления theme.xaml файла:
> ```xaml
> <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
>                     xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
>     <FontFamily x:Key="MainFont">
>         "pack://application:,,,/Resources/Fonts/Inter/#Inter"
>     </FontFamily>
>     <SolidColorBrush x:Key="window_background_color">#661e1e</SolidColorBrush>
>     <SolidColorBrush x:Key="container_background_color">#8f3737</SolidColorBrush>
>     <SolidColorBrush x:Key="book_background_color">#ec1414</SolidColorBrush>
>     <SolidColorBrush x:Key="accent_color">#bf3131</SolidColorBrush>
>     <SolidColorBrush x:Key="text_color">#ffffff</SolidColorBrush>
>     <SolidColorBrush x:Key="hint_color">#d9d9d9</SolidColorBrush>
> </ResourceDictionary>
> ```

Пример оформления theme.xaml файла:
```xaml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <SolidColorBrush x:Key="window_background_color">#661e1e</SolidColorBrush>
    <SolidColorBrush x:Key="container_background_color">#8f3737</SolidColorBrush>
    <SolidColorBrush x:Key="book_background_color">#ec1414</SolidColorBrush>
    <SolidColorBrush x:Key="accent_color">#bf3131</SolidColorBrush>
    <SolidColorBrush x:Key="text_color">#ffffff</SolidColorBrush>
    <SolidColorBrush x:Key="hint_color">#d9d9d9</SolidColorBrush>
    <SolidColorBrush x:Key="danger_color">OrangeRed</SolidColorBrush>
</ResourceDictionary>
```

Данные о цвете указываются в атрибутах SolidColorBrush **только** с именами из примера в HEX формате.

***

# English
_The function is available on version: 0.1.2.0+_

RBTheme (.rbtheme) is a theme file for ReedBooks, represented by a zip archive with the extension .rbtheme. It consists of two files:
1. info.json;
1. [_insert_name_].theme.xaml.

## info.json
The theme metadata file. Contains the following properties:
1. name ("name"). The internal theme name used to identify the theme resource file.
2. DisplayName ("display"). The display name in the customization. **Cannot be localized**.
3. author ("author"). Author of the topic. It is specified in the settings in brackets after the theme name.

The names of json attributes are given in brackets. **All attributes in info.json must be filled in**. An example of the correct layout of the info.json file:
```json
{
    "name": "red.dark",
    "display": "dark (red, high contrast)",
    "author": "ReedBooks"
}
```

## theme.xaml
This is the theme resource file, in fact the main file in the rbtheme archive.

**Mandatory: the file name should be in the format [name(from info.json)].theme.xaml. Other variants of naming this file are not considered by the application.**

> Format description for versions up to 0.2.0.0. The current format is described below. With the next update, the information for versions <0.2.0.0 will be removed.
> Example of theme.xaml file layout:
> ```xaml
> <ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
> xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
> <FontFamily x:Key="MainFont">
> "pack://application:,,,/Resources/Fonts/Inter/#Inter"
> </FontFamily>
> <SolidColorBrush x:Key="window_background_color">##661e1e</SolidColorBrush>
> <SolidColorBrush x:Key="container_background_color">#8f3737</SolidColorBrush>
> <SolidColorBrush x:Key="book_background_color">##ec1414</SolidColorBrush>
> <SolidColorBrush x:Key="accent_color">#bf3131</SolidColorBrush>
> <SolidColorBrush x:Key="text_color">#ffffffff</SolidColorBrush>
> <SolidColorBrush x:Key="hint_color">##d9d9d9d9</SolidColorBrush>
> </ResourceDictionary>
> ```

Example of theme.xaml file layout:
```xaml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <SolidColorBrush x:Key="window_background_color">##661e1e</SolidColorBrush>
    <SolidColorBrush x:Key="container_background_color">#8f3737</SolidColorBrush>
    <SolidColorBrush x:Key="book_background_color">##ec1414</SolidColorBrush>
    <SolidColorBrush x:Key="accent_color">##bf3131</SolidColorBrush>
    <SolidColorBrush x:Key="text_color">#ffffff</SolidColorBrush>
    <SolidColorBrush x:Key="hint_color">##d9d9d9</SolidColorBrush>
    <SolidColorBrush x:Key="danger_color">OrangeRed</SolidColorBrush>
</ResourceDictionary>
```

Translated with DeepL.com (free version)

Example of theme.xaml file layout:
```xaml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <FontFamily x:Key="MainFont">
        "pack://application:,,,/Resources/Fonts/Inter/#Inter"
    </FontFamily>
    <SolidColorBrush x:Key="window_background_color">##661e1e</SolidColorBrush>
    <SolidColorBrush x:Key="container_background_color">##8f3737</SolidColorBrush>
    <SolidColorBrush x:Key="book_background_color">##ec1414</SolidColorBrush>
    <SolidColorBrush x:Key="accent_color">##bf3131</SolidColorBrush>
    <SolidColorBrush x:Key="text_color">#ffffff</SolidColorBrush>
    <SolidColorBrush x:Key="hint_color">##d9d9d9</SolidColorBrush>
</ResourceDictionary>
```

Color data is specified in SolidColorBrush **only** attributes with names from the example in HEX format.