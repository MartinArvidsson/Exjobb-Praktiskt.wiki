#testfall
Det som ska testas är de olika delarna utav spelet, Vad som exakt ska testas är dokumenterat i baskraven. Varje test har ett testID som matchar vilket baskrav som testas, detta syns också dokumenterat i Baskrav


#Testrapport

## Manuella tester:
Testerna som har utförts är uteslutande manuella användartester då jag inte har spenderat tid med att försöka lära mig automatiska tester med hjälp utav unity [Unity test tools released(2013)](http://blogs.unity3d.com/2013/12/18/unity-test-tools-released/) och alla kraven har varit enkla att testa både i unity som editor och genom att skapa en .apk fil som installerats på en android telefon av modell LG G3 för att testa så att det fungerade på en telefon i verkligheten.

Testerna har utförts manuellt vid nästan varje build som gjorts. Dock glömde datum att dokumenteras därför är alla datum samma då de utfördes vid den senaste fungerande versionen av applikationen

###Meny

|TestID|Kategori|Namn på test|Typ av test|Förväntat resulat|Resultat|Status|Datum|
|:-:|:------:|:----------:|:---------:|:---------------:|:------:|:----:|:--:|
|M1|Meny|How to play|Manuellt test|Spelaren ska kunna trycka på att se hur man spelar spelet|Spelaren tas till How To Play genom att trycka på how to play texten|:white_check_mark:|2016-05-28|
|M2|Meny|How to play|Manuellt test|Spelaren ska kunna trycka på tillbaka texten för att tas till startmenyn igen|Spelaren tas till startmenyn genom att trycka på back texten|:white_check_mark:|2016-05-28|
|M3|Meny|How to play|Manuellt test|Spelaren ska kunna trycka på start för att starta spelet|Spelet startas när texten trycks|:white_check_mark:|2016-05-28|



###Styrning
|TestID|Kategori|Namn på test|Typ av test|Förväntat resulat|Resultat|Status|Datum|
|:-:|:------:|:----------:|:---------:|:---------------:|:------:|:----:|:--:|
|S1|Styrning|Touch pad|Manuellt test|Genom att röra touchpaden åt olika håll ska spelaren åka åt det hållet|Spelaren föjer riktingen på touchpaden|:white_check_mark:|2016-05-28|
|S2|Spelplan|Movement|Manuellt test|Spelaren ska inte kunna åka utanför de gråa väggblocken. |Genom att styra ut utanför blocken stannar spelaren vid kanten.|:white_check_mark:|2016-05-28|
|S3|Spelare|Hastighet|Manuellt test|Spelaren ska stanna när spelaren släpper touchpaden|Genom att röra sig och sedan lyfta fingret ifrån touchpaden stannar spelaren då touchpaden återgår till standardläget|:white_check_mark:|2016-05-28|

###Spellogik
|TestID|Kategori|Namn på test|Typ av test|Förväntat resulat|Resultat|Status|Datum|
|:-:|:------:|:----------:|:---------:|:---------------:|:------:|:----:|:--:|
|SL1|Fiender|Fiendekollison|Manuellt test| När en fiende träffar en vägg ska den studsa tillbaka |Fienden studsar mot väggarna|:white_check_mark:|2016-05-28|
|SL2|Fiender|Fiendekollison|Manuellt test| När en fiende träffar en "buildingwall" ska den studsa tillbaka och spelaren ska förlora ett liv |Fienden studsar mot väggarna och spelaren förlorar liv|:white_check_mark:|2016-05-28|
|SL3|Spelare|Fiendekollision|Manuellt test|Genom att köra över en fiende ska spelaren förlora direkt |Spelaren dör inte och fienden kan inte längre skada spelaren då den fastnar i väggen|:red_circle:|2016-05-28|
|SL4|Spelare|Fillfunction|Manuellt test|När spelaren lyckats navigera från en vägg till en annan ska arean fyllas i där det inte finns fiender |Om ingen fiende finns inom området fyller planen med väggblock|:white_check_mark:|2016-05-28|
|SL5|Spellogik|Maxtid |Manuellt test|Om tiden tar slut ska spelaren tas tillbaka till startmenyn |Tiden tar slut och spelaren tas till startmenyn |:white_check_mark:|2016-05-28|
|SL6|Spellogik|Spelarliv|Manuellt test|Om spelaren förlorar alla tre liv ska banan startas om | spelaren blir av med alla tre liv och nivån startas om|:white_check_mark:|2016-05-28|
|SL7|Spellogik|Totala försök|Manuellt test|Om spelaren förlorar alla tre liv  tre gånger ska man tas till startmenyn| spelaren blir av med alla tre liv tre gånger och man tas till startmenyn|:white_check_mark:|2016-05-28|
|SL8|Spellogik|Vinna banan |Manuellt test|Om spelaren fyller tillräckligt med block ska nästa nivå med fler fiender och högre antal block att fyllas startas|Nästa bana startas och svårighetsgraden ökar |:white_check_mark:|2016-05-28|
|SL9|Spellogik|Poängblock |Manuellt test|Spelaren ska inte kunna åka över samma block flera gånger och få score|Varje block ger poäng max 1 gång per nivå |:white_check_mark:|2016-05-28|



