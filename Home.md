# MakeMeHandwriting wiki!

## Introduction
MakeMeHandwriting (alias MMH) is my first SWIFT 3 (just Swift) App. It was a little challenge to develop MakeMeHandwriting in SWIFT 3. MakeMeHandwriting transform a text, typed by the user, in a handwriting text (PNG format). The user just have to type his text, choose the font and the color, and touch the "Generate" Button to enjoy. The user will be able to share (email, sms, social network...) his image or do it again !
Development side, MMH use handwriting.io API. You have just to send your text with some parameters (font, color, size of the text and size of the image view) and it returns the image with the handwriting text.

## Technical choices
### Architecture
To develop this app, I choose the classical "Apple MVC". I know, it is not the most stable of the iOS Architecture (despite MVVC, MVP or Viper). But I had a time constraint and it is the one I know the best (and the most simple too). So I have chosen this one to be faster and keep time to develop other features.

### Framework
Still in my problem of time optimization, I used some framerworks : 
* [Alamofire](https://github.com/Alamofire/Alamofire) : HTTP Network library in Swift
* [SDWebImage](https://github.com/rs/SDWebImage) : This library provides an async image downloader with cache support
* [SwiftValidator](https://github.com/jpotts18/SwiftValidator) : a rule-based validation library for Swift.
* [SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON) : library to deal easily with JSON data in Swift.
I used [CocoaPod](https://cocoapods.org) to install easier all of these librairies.

## Other Choices
### Design
I wanted an app beautiful, simple, easy-to-use, lightweight, fluid and user friendly. So, that's why I made these choices : 
* Green color ? To give an happy, fun and childlike atmosphere
* 3 views ? To aerate (the code and the ui elements) and because, on an iPhone, this is the behavior I expect as a user ... from my point of view :)
* theses square buttons ? Clean, less aggressive, more simple for user... and beautiful !

### Features
Originally, I have to implement a field for the user, a button to start the transformation and an area to view the result. I looked at what opportunities with this API and what, as a user, I could expect, and I list some improvements to implement. All of them are listed on the [issues](https://github.com/axelhugon/MakeMeHandwriting/issues) of the repo.
It is possible to see what I did, and what I would have to do with more time.
After the first implementation (API and design basics), I started to work with what was close to my heart, what might surprise and what I considered like "something more" in the user experience. Then, depending of the time remaining, I chose what I could achieve more innovative (leaving aside what was "only" lines of codes).

