# bang mursid | baby

*After failing to cook "udang balon", Mursid has a plan for his next content. He will make his own trend by cooking something special. He wrote the recipe carefully and gave it to you first, asking you to keep it secret. Oke welll... markicob!*

**Attachment:** `recipe.txt`
**Author:** meezchy

**Solution:**

At first I checked the file with `file`, `binwalk`, and `exiftool`, but nothing looked suspicious. So I opened the file. The first thing I noticed was the numbers in the Ingredients list:

```
125cupsairesteh,33gcaberawitneraka,71mljahekental,78cupsmieinstancampur,52gtepungserbaguna,76mljeruknipis,48cupssusukental,53ggaramdapur,51mlminyakjelantah,95cupsessencevanilla,110gpalabubuk,65mlsariapel,95gcukamakan,55cupsbawangputih,52mladonanbasah,72gmaduhutan,87cupsgandum utuh,123mlgulacair,82gnasiputih,73cupseskrimvanilla,84mlsaustomat,69gterongungu,80cupspaprikamerah
```

I took only the numbers:

`125 33 71 78 52 76 48 53 51 95 110 65 95 55 52 72 87 123 82 73 84 69 80`

Converting from decimal to ASCII gives `}!GN4L053_nA_74HW{RITEP`. It looks like a flag format, but reversed. So I reversed the numbers and converted them to ASCII:

![](../assets/regen_706d387b12.png)

**Flag:** `PETIR{WH47_An_350L4NG!}`
