#### export a vcard like this

![](https://raw.githubusercontent.com/ogaida/usd/master/images/vcard.png)

then you might import this `vcf`-file in any contact software. Feel free to extend the vcard fields. The fields are assigned in a erb-template:

```ruby
    cnt = loadcon.search("cnt",{'fields' => "*","wc" => "email_address = '#{email}' and delete_flag = 0"})[0]
    template = ERB.new <<-EOF
BEGIN:VCARD
VERSION:2.1
N;LANGUAGE=de:;<%= last_name %>;<%= first_name %>
FN:<%= last_name %>, <%= first_name %>
TEL;WORK;VOICE:<%= phone_number %>
TEL;CELL;VOICE:<%= mobile_phone %>
EMAIL;PREF;INTERNET:<%= email_address %>
X-MS-OL-DEFAULT-POSTAL-ADDRESS:0
X-MS-OL-DESIGN;CHARSET=utf-8:<card xmlns="http://schemas.microsoft.com/office/outlook/12/electronicbusinesscards" ver="1.0" layout="left" bgcolor="ffffff"><img xmlns="" align="fit" area="16" use="cardpicture"/><fld xmlns="" prop="name" align="left" dir="ltr" style="b" color="000000" size="10"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="telwork" align="left" dir="ltr" color="d48d2a" size="8"><label align="right" color="626262">Geschäftlich</label></fld><fld xmlns="" prop="telcell" align="left" dir="ltr" color="d48d2a" size="8"><label align="right" color="626262">Mobiltelefon</label></fld><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/><fld xmlns="" prop="blank" size="8"/></card>
REV:<%= time %>
END:VCARD
    EOF
```

for details look at the `rusdc` file.