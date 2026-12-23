# Third Party Notices

Cirque uses the following third-party and AndroidX components.

This notice is a practical release-readiness summary. Before a public store release, verify exact transitive dependency versions and license text from the final release build.

## Android / AndroidX

- Android Gradle Plugin
- AndroidX Core KTX
- AndroidX Activity Compose
- AndroidX Lifecycle Runtime Compose
- AndroidX Lifecycle ViewModel Compose
- AndroidX DataStore Preferences
- AndroidX Media3 Common
- AndroidX Media3 ExoPlayer
- AndroidX Media3 Session
- AndroidX Media3 Cast
- AndroidX MediaRouter
- AndroidX Compose Foundation
- AndroidX Compose Material Icons Extended
- AndroidX Compose Material3
- AndroidX Compose UI
- AndroidX Compose UI Tooling
- AndroidX Compose UI Test

AndroidX libraries are generally distributed under the Apache License 2.0.

## Google Play services

- Google Cast SDK (`play-services-cast-framework`), used for Chromecast. It is distributed by Google under the Android Software Development Kit License and Google APIs Terms of Service, not an open-source license.

## Kotlin

- Kotlin Android plugin
- Kotlin Compose compiler plugin
- Kotlin Serialization plugin
- Kotlinx Coroutines
- Kotlinx Serialization JSON

Kotlin and Kotlinx libraries are generally distributed under the Apache License 2.0.

## Dependency Injection

- Dagger Hilt
- Hilt Navigation Compose
- KSP

Dagger/Hilt and KSP are generally distributed under the Apache License 2.0.

## Networking

- Retrofit
- Retrofit Scalars Converter
- OkHttp
- OkHttp Logging Interceptor

Retrofit and OkHttp libraries are generally distributed under the Apache License 2.0.

## Images

- Coil Compose

Coil is generally distributed under the Apache License 2.0.

## Testing

- JUnit
- Kotlinx Coroutines Test
- AndroidX Compose UI Test JUnit4

JUnit 4 is generally distributed under the Eclipse Public License 1.0. AndroidX and Kotlinx test libraries are generally distributed under the Apache License 2.0.

## Native audio (Bit-perfect USB playback)

Cirque's USB transport and FLAC decoding are Cirque's own code, written clean-room. They link only the libFLAC library below.

- libFLAC, Copyright (C) 2000-2009 Josh Coalson,
  (C) 2011-2025 Xiph.Org Foundation. The libFLAC library is distributed under the BSD-style Xiph license (COPYING.Xiph). The upstream FLAC source also contains
  `COPYING.GPL`, `COPYING.LGPL` and `COPYING.FDL`, which apply to other parts of the FLAC project
  (such as its command-line tools and documentation), not to the libFLAC library.

### libFLAC licence text (COPYING.Xiph)

```text
Copyright (C) 2000-2009  Josh Coalson
Copyright (C) 2011-2025  Xiph.Org Foundation

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

- Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.

- Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

- Neither the name of the Xiph.Org Foundation nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE FOUNDATION OR
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
