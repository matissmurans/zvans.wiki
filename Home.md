**komanda:** Matiss 

**komandas nosaukums-** zvans

saja projekta velos izveidot zvanu ar raspberry palidzibu kas spetu dot majas ipasniekam zinu , kad pie durvim kads zvana
un velas tikt ieksa. si doma man piesaistija jo uzskatu ka tas ir vajadzigs katrai majai. tas palidzetu cilvekiem kuri iezi celo ,strada darza vie citas iestades un vienkarsi kurliem cilvekiem.
mans plans: izveidot durvu zvanu kas nosutitu zinu uz telefona aplikaciju.

**projekta ideja**

izveidot durvju zvanu kas būs savienot ar raspberry pi un nodods ienākošās ziņas tālāk uz web saitu kur tu varēsi to redzēt jebkurā vietā kur tu būtu.

**Darba plāns.**

**1.** izveidot kodu python durvju zvanam.

**2.** izveidot web saiti.

**3.** izveidot prototipu durvju zvanam un savienot ar raspberry.

**4.** savienot visus kopā lai strādātu un funkcionetu secīgi.

**1.nedēļa** 21.-28. aprilis.

**Mērķi**

**1.** izveidot kodu pogaikurs darbojas ar raspbery pi.

**2.** izveidot GitHub lapu un sakt to aizpildit ar nedelas paveikto.

**3.** izveidot grupas bildi.

**Paveiktais**

**1.** pa šīm brīvdienām esmu izveidojis kodu durvju zvanam(pirmo dalu) :

import RPi.GPIO as GPIO

from time import sleep

GPIO.setmode(GPIO.BCM)

GPIO.setup(18, GPIO.IN, pull_up_down=GPIO.PUD_UP)

while True:

input_state = GPIO.input(18)

if input_state == False:

print ("The button works!")

sleep(0.1)

**2.** registrejos GitHub lapa un saku pildit uzdoto.

**3.** izveidoju grupas bildi.

**2.nedēļa** 1-15 maijam

**Mērķi**

**1.** izveidot majaslapu.

**2.** savienot raspbbery pi caur wifi ar majaslapu.

**3.** parbaudit vai majaslapa strada un spej sazinaties ar raspbbery pi .

**Paveiktais**

**1.** izveidoju majaslapu caur **Visual Studio Code** , tas nozime ka nepareizi biju sapratis uzdevumu.

**2.** neizdevas savienot majaslapu ar raspbeery pi.

**3.** nav ko parbaudit

**3.nedēļa** 16-21 maijam

**1.** izveidot prezentaciju , lai spetu aiztavet nepabeigto darbu.

**2.** sagatavoties morali , publiskajam pazemojumam klases prieksa.

**3.** izveidot runu savai prezentacijai.

**Paveiktais**

**1.** ir izveidota prezentacija un tas noformejums.

**2.** nespeju tam sagatavoties, to nevar paredzet kads skolotajam pus noskanojums.

**3.** runa ir sagatavota un pardomata prezentesanai.

