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

