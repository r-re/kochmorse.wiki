# KochMorse - A morse-code tutor

KochMorse is a simple morse-code tutor using the [Koch method](http://www.qsl.net/n1irz/finley.morse.html). It is written in C++ and uses [Qt5](https://qt-project.org) for the graphical user interface (GUI). 

<img src="http://i60.tinypic.com/mlnhqc.png" alt="Koch Morse in action." align="middle"/>

KochMorse runs under Linux, MacOS X and even under Windows. See the [Install](https://github.com/hmatuschek/kochmorse/wiki/Install) wiki page for details.


## Features
Below, you will find a list of features of the current KochMorse release.

 * A morse tutor using the [Koch method](https://github.com/hmatuschek/kochmorse/wiki/Tutors#koch-tutor).
 * A [random morse tutor](https://github.com/hmatuschek/kochmorse/wiki/Tutors#random-tutor) -- Allows to select a set of characters and prosigns for practicing.
 * A [generated text tutor](https://github.com/hmatuschek/kochmorse/wiki/Tutors#generated-text-tutor) -- This tutor allows you to listen to a plain-text file or to a text generated from a set of rules like [random QSOs](https://github.com/hmatuschek/kochmorse/wiki/Tutors#generated-qsos), [words](https://github.com/hmatuschek/kochmorse/wiki/Tutors#random-q-codes-and-words), [call signs](https://github.com/hmatuschek/kochmorse/wiki/Tutors#call-signs) and even [user-defined rules](https://github.com/hmatuschek/kochmorse/wiki/TextGen).
 * A [transmit tutor](https://github.com/hmatuschek/kochmorse/wiki/Tutors#transmit-tutor) -- Connect your practice tone-generator to your microphone input and check your  transmissions with KochMorse.
 * A [QSO tutor](https://github.com/hmatuschek/kochmorse/wiki/Tutors#chat-tutor) -- This tutor is a combination of the transmit tutor and the generated QSO tutor. Call CQ and KochMorse will answer.
 * Different speed of characters and pauses. This allows to practice the reading in full speed, while having enough time to write the character down.
 * Different tones for dashes and dots.
 * Keying style -- Simulates straight key or bug-style dash/dot-length jitter.
 * Noise audio effect -- Increases the difficulty to read the morse code for practicing.
 * Fading audio effect -- Periodically fades the morse signal for practicing. In conjecture with
   the noise effect, it simulates the conditions on HF bands pretty well.
 * QRM effect -- Increases the difficulty to read the morse code by simulating parallel QSOs nearby.


# How to use KochMorse

The KochMorse application is intended to *teach* the morse code rather than for practicing it for specific occasions. For the latter case there are other more specialized applications like [Morse Runner](https://github.com/VE3NEA/MorseRunner).

## Learning CW with the Koch method
KochMorse allows (as the name suggests) to learn reading CW using the Koch method. There are basically two ways to learn CW. One way is to memorize the Morse code-table and start with a very slow speed like <5 WPM. Once you master that speed you increase the speed slowly. This method has the advantage to learn the code very quickly (within a couple of days) but the disadvantage that you build a lookup table in your brain that maps a series of dits and dahs to a character. Once you reach a speed of about 10WPM, this lookup table method gets unfeasible. You are simply not able to reliable read and remember the pattern of individual dits and dahs for higher speeds. 

To overcome this _speed limit_, one has to avoid this lookup table at all. For typical CW speeds on the band (> 15WPM) you need to associate the *rhythm* with its character in a reflex like manner. The Koch method tries to do exactly that. You will start to learn the rhythms of the characters from the beginning at full speed (e.g., between 15 and 20 WPM), way to fast to read individual dits and dahs. Although it takes much longer to learn this reflex-like association of rhythm and character compared to memorizing a lookup table, you will likely be faster in achieving the desired on-the-air speed. 

 