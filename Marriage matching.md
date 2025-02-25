Romeo is an NS GSOH M Veronian (non-smoking, living in Verona, very humorous male). Based on Juliet's WLTM (Would Like to Meet) condition, is Romeo suitable?


The has table provides individual personality traits for each person:

 <img width="339px" height="241px" src="http://img.raqsoft.com.cn/docx/1737858376039100.png">

The WLTM table displays the personality traits that each person expects to match:

<img width="358px" height="256px" src="http://img.raqsoft.com.cn/docx/1737858376142100.png">

Please find all suitors who meet Juliet's requirements.

|  | A |
| --- | --- |
| 1 | =T("has.txt") |
| 2 | =T("Wltm.txt") |
| 3 | =A1.group(Name) |
| 4 | =A2.select(Name=="JULIET").(QUALITY) |
| 5 | =A3.select(~.(Has_Quality).pos(A4)!=null).(Name) |

<a href="https://try.esproc.com/splx?4Ja" target="_blank">https://try.esproc.com/splx?4Ja</a>

A1 reads out each person's personality traits, A2 reads out their demand conditions.

A3 groups the candidates' personality traits by name, and A4 lists Juliet's required personality traits:

<img width="161px" height="101px" src="http://img.raqsoft.com.cn/docx/1737858376202100.png">

In SPL, use A.pos(B)!=null can determine whether A contains all members of B in two sequences. A5 Selects the group that meets Juliet's requirements and list their names:

<img width="161px" height="41px" src="http://img.raqsoft.com.cn/docx/1737858375940100.png">


