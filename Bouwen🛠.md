# Bouwen

Mijn zelfgevonden materie is [een code voorbeeld](https://codesandbox.io/s/css-flip3d-card-with-two-images-svelte-2gl9c?file=/App.svelte) waarbij er 1 kaartje om wordt geflipt met Svelte. Ik heb dit eerst in [de code](https://github.com/Maaike0904/your-tribe-for-life-squad-page/commit/8fb4d7c4b43f9dd3ee6affa77adfbd57b959ba00) geplaatst. 


De code werkt doordat de kaartjes een class met flipped hebben meegekregen. Deze class is ook een variabel en staat nu standaard op false, met een onclick wordt de status veranderd naar true waarbij de class flipped wordt geactiveerd. In de class flipped wordt gezegd dat het kaartje 180 graden moet draaien.


Toen ik de code op de juiste manier om de for each loop voor de members had gezet, draaide alle member tegelijk. Met behulp van Chatgpt kwam ik erachter dat ze allemaal tegelijk draaide omdat het om de hele loop heen stond. Vervolgens heb ik in javascript ook een for each loop geschreven voor het draaien van ieder kaartje. Dat heb ik gedaan door een [array](https://github.com/Maaike0904/your-tribe-for-life-squad-page/blob/180d2c94d0fef04340179ad5d382122a0e8c15cd/src/lib/slices/Members/index.svelte#L6) aan te maken, en een functie die de status van de kaartjes toggled naar true of false.

## Bronnen

https://codesandbox.io/s/css-flip3d-card-with-two-images-svelte-2gl9c?file=/App.svelte