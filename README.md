# Rickshaw Run - Zama City

Ek chhota arcade game: auto-rickshaw chalao, sawari (hara) pakdo, traffic (laal) se bacho.
Meter bharta hai - 9 sawari par meter poora, +5 bonus. 40 score = jeet, 3 life, 90 second.

## Ye kisse bana hai
- Base kit: [OpenGame](https://github.com/nexu-io/opengame) ka `templates/game-kits/arcade-2d` starter (Apache-2.0).
- Game ke rules, meter mechanic aur rang mere hain (`logic.js`, `client.js` ka palette).
- Kit ka contract wahi hai: `meta/config/setup/validateAction/applyAction/isGameOver/viewFor/pilot/referenceRoute/summarize`.

## Test (bina browser)
`pilot` policy se chalaya gaya: 40 score, jeet, 2 meter. Kuch na karne wala player: 0 life, haar.
Yani game jeeta ja sakta hai, aur khaali baith kar jeet nahi hoti.

License: Apache-2.0 (OpenGame ke saath, upstream NOTICE ke mutabik).
