The SPI accepts four bytes in the order RED | BLUE | GREEN | ROW, where RED is the zeroth byte and ROW is the third.
The first three are color bytes: if there's a 0 in the nth bit of a color byte, the nth LED is that color. Note that only one color can be on at a time.
The ROW byte has 1 in the nth byte to write to the nth row. Multiple rows can be selected in one call.

For example, writing 0xFFFFFFFF (all ones) turns every row off.