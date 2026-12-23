# News App

A headline reader for NewsAPI, built as a learning path through MVVM, RxJava, Room and Data Binding on Android.

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![RxJava](https://img.shields.io/badge/RxJava-2-B7178C)
![Status](https://img.shields.io/badge/status-not%20maintained-lightgrey)

## Features

- Top headlines by country from [NewsAPI](https://newsapi.org/), with pull to refresh
- Keyword search with its own results screen
- Article detail and bookmarks saved in Room
- The API key is read from a small native library (`app/src/main/jni`) instead of a Kotlin constant

## How it's built

| Package | What's in it |
| --- | --- |
| `network/` | Retrofit client with the RxJava 2 call adapter |
| `news/`, `bookmark/` | ViewModels and adapters for the list, detail and bookmarks |
| `database/` | Room database and DAO |
| `views/` | Activities and fragments, using Data Binding |
| `foundation/` | Base activity and ViewModel |

Kotlin · MVVM · RxJava 2 · Retrofit · Room · Data Binding · Navigation Component · Glide

## Running it

Get a free key from NewsAPI, put it in `app/src/main/jni/keys.c`, and run on API 23 or newer (the NDK is needed for the native key library).

## Status

Built over a week in December 2020 and not maintained since. It targets SDK 30.
