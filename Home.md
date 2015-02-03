# Arabic betacode

The main goal is to make typing Arabic text possible and easy on any machine.
The betacode is similar to the [arabTex system](http://www2.informatik.uni-stuttgart.de/ivi/bs/research/arab_e.htm).

## Basic principles:
Every Arabic letter is betacoded with its usual one-letter equivalent, preceded, if necessary with a technical symbol:
* **\_** -- if letter is commonly transliterated with an additional macron below or beneath
* **.**, or **\*** -- if letter is commonly transliterated with a dot below or beneath
* **^** -- if letter is commonly transliterated with a caret


## Alphabetic letters

| betacode | translit | Arabic |
|----------|-----------------|---------------|
| **\_a** | ā | *alif* |
| **b** | b | *bā’* |
| **t** | t | *tā’* |
| **\_t** | ṯ | *thā’* |
| **^g, j** | ǧ | *jīm* |
| **^c** | č | *chīm / Persian* |
| **\*h, .h** | ḥ | *ḥā’* |
| **\_h** | ḫ | *khā’* |
| **d** | d | *dāl* |
| **\_d** | ḏ | *dhāl* |
| **r** | r | *rā’* |
| **z** | z | *zayn* |
| **s** | s | *sīn* |
| **^s** | š | *shīn* |
| **\*s, .s** | ṣ | *ṣād* |
| **\*d, .d** | ḍ | *ḍād* |
| **\*t, .t** | ṭ | *ṭā’* |
| **\*z, .z** | ẓ | *ẓā’* |
| **`** | ʿ | *‘ayn* |
| **\*g, .g** | ġ | *ghayn* |
| **f** | f | *fā’* |
| **\*k, .k, q** | ḳ | *qāf* |
| **k** | k | *kāf* |
| **g** | g | *gāf / Persian* |
| **l** | l | *lām* |
| **m** | m | *mīm* |
| **n** | n | *nūn* |
| **h** | h | *hā’* |
| **w** | w | *wāw* |
| **\_u** | ū | *wāw* |
| **y** | y | *yā’* |
| **\_i** | ī | *yā’* |


## Non-alphabetic letters

| **betacode** | translit | Arabic |
|----------|-----------------|---------------|
| **'** | ʾ | *hamzaŧ* |
| **/a** | á | *alif maqṣūraŧ* |
| **:t** | ŧ | *tā’ marbūṭaŧ, add +, if in idafa (`\_amma:t+ Ba.gd\_ad)* |

## Vowels

| **betacode** | translit | Arabic |
|----------|-----------------|---------------|
| **~a** | ã | *dagger alif* |
| **a** | a | *fatḥaŧ* |
| **u** | u | *ḍammaŧ* |
| **i** | i | *kasraŧ* |
| **^n, .n, \_n, \*n** | ȵ | *n of tanwīn* |
﻿

## betacode example
```
.kul huwa all~ahu_ a.hadu.n all~ahu_ al-.samadu_ lam yalid wa-lam y_ulad wa-lam yakun lahu kufu'a.n a.hadu.n

wa-.k_amat `_amma:t+u_ Ba.gd_ada_ li-yusallima al-_hal_ifa:ta_ al-Man.s_ura_ `al/a ruj_u`i-hi min al-K_ufa:ti_

al-.hamdu li-Ll~ahi
```


## betacodeToTranslit() --- converted to one-to-one translit system (used for conversion into all other)
```
ḳul huwa allãhu aḥaduȵ allãhu al-ṣamadu lam yalid wa-lam yūlad wa-lam yakun lahu kufuʾaȵ aḥaduȵ

wa-ḳāmat ʿāmmaŧu Baġdāda li-yusallima al-ḫalīfaŧa al-Manṣūra ʿalá ruǧūʿi-hi min al-Kūfaŧi

al-ḥamdu li-Llãhi
```

## betacodeToSearch() --- converted to simplified transliteration suitable for search/alphabetization
```
qul huwa allah ahad allah al-samad lam yalid wa-lam yulad wa-lam yakun lahu kufuan ahad

wa-qamat ammat Baghdad li-yusallima al-khalifa al-Mansur ala rujui-hi min al-Kufa

al-hamdu li-Llahi
```

## betacodeToLOC() --- converted to the Library of Congress scheme
```
qul huwa allāh aḥad allāh al-ṣamad lam yalid wa-lam yulad wa-lam yakun lahu kufuʾ aḥad

wa-qāmat ʿāmmat Baghdād li-yusallima al-khalifa al-Manṣur ʿalā rujuʿi-hi min al-Kufa

al-ḥamdu li-Llāhi
```

### betacodeToArabic() --- converted to Arabic (hamza orthography not implemented yet)
```
قُلْ هُوَ ﭐلـلّٰـهُ أَحَدٌ ﭐلـلّٰـهُ ﭐلصَّمَدُ لَمْ يَلِدْ وَلَمْ يُولَدْ وَلَمْ يَكُنْ لَهُ كُفُءً أَحَدٌ

وَقَامَتْ عَامَّةُ بَغْدَادَ لِيُسَلِّمَ ﭐلْخَلِيفَةَ ﭐلْمَنْصُورَ عَلى رُجُوعِهِ مِنْ ﭐلْكوفَةِ

ﭐلْحَمْدُ لِـلّٰـهِ
```
