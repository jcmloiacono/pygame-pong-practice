# Pygame Pong Practice

[English](#english) | [Italiano](#italiano)

## English

A Python and Pygame Pong exercise developed following the [mclibre.org Pong lesson](https://www.mclibre.org/consultar/python/lecciones/pygame-pong.html) by Bartolomé Sintes Marco, which credits teaching activities by Daniel Benzal García.

The original source was separated from [Python3 Personal](https://github.com/jcmloiacono/Python3-Personal). It includes a player-controlled paddle, a computer-controlled paddle and a score counter.

During separation, the missing ball and paddle images were replaced with shapes drawn using Pygame, and the frame clock was reused. The player moves the left paddle with **W** and **S**; closing the window ends the game.

### Run locally

Requires Python 3, Pygame and a graphical desktop:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python pong.py
```

### License

The mclibre.org lesson is distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [LICENSE](LICENSE) for attribution and links to the license.

## Italiano

Un esercizio Pong in Python e Pygame sviluppato seguendo la [lezione Pong di mclibre.org](https://www.mclibre.org/consultar/python/lecciones/pygame-pong.html) di Bartolomé Sintes Marco, che cita le attività didattiche di Daniel Benzal García.

Il codice originale è stato separato da [Python3 Personal](https://github.com/jcmloiacono/Python3-Personal). Comprende una racchetta controllata dal giocatore, una controllata dal computer e un contatore del punteggio.

Durante la separazione, le immagini mancanti della palla e delle racchette sono state sostituite con forme disegnate da Pygame e il clock dei fotogrammi è stato riutilizzato. Il giocatore muove la racchetta sinistra con **W** e **S**; la chiusura della finestra termina la partita.

### Esecuzione locale

Sono necessari Python 3, Pygame e un desktop grafico:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python pong.py
```

### Licenza

La lezione di mclibre.org è distribuita con licenza [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Vedi [LICENSE](LICENSE) per l'attribuzione e i collegamenti alla licenza.
