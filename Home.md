
There is 3 Blueprint Functions to Convert Chinese characters.
Anyone who needs to convert Chinese strings between in simplified chinese and traditional Chinese will know how to use it from the function name and passed parameter type!

# How to set up

1:Find "EasyOpencc" Plugin

2:Enable The Plugin

![StepEnable](https://github.com/user-attachments/assets/84735079-d862-4d42-9c8c-4132f7c05f00)

# How to use

1：Call BlueprintFunction "OpenccEasyConvert" to convert a String

       pram Text: the text to convert

       pram Type: the conversion type, see ConversionType enum for available options or the next picture

       return: the converted text

2： BlueprintFunction “ConvertToSimplified("Traditional Text")” Equals “OpenccEasyConvert(Traditional Text, ConversionType::T2S)”

3： BlueprintFunction “ConvertToTraditional("SimplifiedText")” Equals “OpenccEasyConvert(SimplifiedText, ConversionType::S2T)”







