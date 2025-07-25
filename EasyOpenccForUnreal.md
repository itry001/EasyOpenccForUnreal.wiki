
There is 3 Blueprint Functions to Convert Chinese characters.
Anyone who needs to convert Chinese strings between in simplified chinese and traditional Chinese will know how to use it from the function name and passed parameter type!

# How to set up

1:Find "EasyOpencc" Plugin

2:Enable The Plugin

![StepEnable](https://github.com/user-attachments/assets/84735079-d862-4d42-9c8c-4132f7c05f00)

# How to use

Call BlueprintFunction "OpenccEasyConvert" to convert a String

pram Text: the text to convert

pram Type: the conversion type, see ConversionType enum for available options

return: the converted text

<img width="1773" height="507" alt="image" src="https://github.com/user-attachments/assets/c70533a5-0c29-42a6-a27b-b59bbf6831be" />

# The "ConversionType" Tips 

HK2S:Traditional Chinese (Hong Kong Standard) to Simplified Chinese")

HK2T:Traditional Chinese (Hong Kong variant) to Traditional Chinese")

JP2T:New Japanese Kanji (Shinjitai) to Traditional Chinese Characters (Kyūjitai)")

S2HK:Simplified Chinese to Traditional Chinese (Hong Kong Standard)")

S2T:Simplified Chinese to Traditional Chinese ")

S2TW:Simplified Chinese to Traditional Chinese (Taiwan Standard) ")

S2TWP:Simplified Chinese to Traditional Chinese (Taiwan Standard) with Taiwanese idiom ")

T2HK:Traditional Chinese to Traditional Chinese (Hong Kong Standard) ")

T2S:Traditional Chinese to Simplified Chinese ")

T2TW:Traditional Chinese to Traditional Chinese (Taiwan Standard) ")

T2JP:Traditional Chinese Characters (Kyūjitai) to New Japanese Kanji (Shinjitai) ")

TW2S:Traditional Chinese (Taiwan Standard) to Simplified Chinese ")

TW2T:Traditional Chinese (Taiwan standard) to Traditional Chinese ")

TW2SP:Traditional Chinese (Taiwan Standard) to Simplified Chinese with Mainland Chinese idiom ")



