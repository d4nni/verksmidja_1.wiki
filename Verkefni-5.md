# Verkefni 5
### 5.1
* [Verkefni 5.1 Youtube](https://www.youtube.com/watch?v=mCBXpCPsNA8)
* i. Ef að viðnám væri sett í 5V í staðinn fyrir Ground myndi rafrásin ekki virka og ljós myndi ekki koma vegna þess að viðnámið er tengt við neikvæðan enda perunnar og þarf því að fá neikvæðan straum.
* ii. Ef pinni 2 væri ekki tengdur við jörð myndi hann ekki geta verið tengdur við 5V með engu viðnámi eins og hann þarf að gera til þess að koma rafmagninu í LED peruna.
* iii. If buttonState == HIGH
       DigitalWrite(13, LOW);
       else
       DigitalWrite(13, HIGH);
* [Tengill á Kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/Pushbutton_code.ino)
### 5.2
* [Verkefni 5.2 Youtube](https://www.youtube.com/watch?v=xR86AOw15xc&list=PLQUuyn9AOppHpBjzU6sFl4mPP_NPw6vlJ&index=2)
* i. ADC eða analog to digital converter breytir analog straum á milli 0V - 5V yfir í bil talna milli 0-1023.
* ii. Ef að maður tengir digital skynjara við analog pinna gerist ekkert sérstakt af því að það breytist yfir í digital tengingu vegna ADC.
* [Tengill á Kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/PotentioMeter_code.ino)
### 5.3
* [Verkefni 5.3 Youtube](https://www.youtube.com/watch?v=umsV8cG4-OM&list=PLQUuyn9AOppHpBjzU6sFl4mPP_NPw6vlJ&index=4&t=0s)
* i. Baud stendur fyrir bits per second og ef að tölunni er breytt úr 9600 í Serial.begin línunni, hún t.d. hækkuð, þá ferðast bitarnir hraðar.
* [Tengill á kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/Serial_Monitor.ino)
### 5.4
* [Verkefni 5.4 Youtube](https://www.youtube.com/watch?v=j04nCVh06yQ)
* i. analogWrite tekur inn tvo hluti og það þarf að vera á milli 0-255. map fallið tekur inn 5 hluti og metur það gildin í sensorValue og margfaldar það þannig að 0-1023 verði 0-255. analogWrite þarf að vera á bilinu 0 til 255 svo að það geti skrifað.
* [Tengill á kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/PhotoResistor_code.ino)
### 5.5
* [Verkefni 5.5 Youtube](https://www.youtube.com/watch?v=GpwVm245MEo)
* i. Ef að maður ætlar að breyta kóðanum þannig að serial monitor sýni bara cm þá tekur maður bara inches út og þá koma bara cm.
* ii. Timeout í fallinu er fyrir hvað púlsinn bíður í margar micro sek áður en hann fer af stað.
* [Tengill á kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/Ultrasonic_Distance_Sensor_code.ino)
### 5.6
* [Verkefni 5.6 Youtube](https://www.youtube.com/watch?v=SxLDuXVevww)
* i. Rafþéttir eða capacitor er notaður til þess að rafrásin geti gengið í eitthvern tíma þótt hún missi tengingu við rafmagn. Rafþéttirinn hleður í sig rafmagni á meðan rásin er tengd og geymir það svo þar til það er notað í rafrásina. Það sem ber að varast þegar verið er að nota rafþéttir er að maður getur fengið straum frá honum ef maður fiktar of mikið í honum.
* ii. Servo mótorar eru þannig byggðir að þeir geta einungis færst á bilinu 0-180 gráður og þeir snúast ekki áfram og áfram heldur færast þeir á ákveðinn stað og halda sig þar.
* [Tengill á kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/Project5_MoodCue_code.ino)
### 5.7
* [Verkefni 5.7 Youtube](https://www.youtube.com/watch?v=78l7r7WRX7o)
* i. Verkhlutfall eða duty cycle er mælieining í prósentum yfir hversu lengi merki í rafmagni er á eða on og af eða off. Það tengist tíðni eða frequency þannig að verkhlutfallið er með ákveðin "cycles", þar sem eitt "cycle" er frá því straumurinn er á og af. Hversu mörg svoleiðis "cycle" eru á einni sekúndu væri talað um það í (töluna) hertz á sek. 
* ii. Tíðni eins og áður kom fram er hversu mörg "cycles" eða hertz eru á sekúndu.
* [Tengill á kóðaskrá](https://github.com/d4nni/verksmidja_1/blob/master/Light_Theremin_code.ino)      
