# Introduction

Tor2web implements the **GetTor** feature in order to make the adoption of Tor Browser to be as easy as possible for the user. 
It provides an easy and quick alternative to download the Tor Browser when the user can't connect to torproject.org for different reasons (censorship or plausible deniability).

# How to use it

To use this feature the user just needs to click the link of a Tor2web instance and add the */gettor* suffix. For instance:

    https://demo.globaleaks.org/gettor

To download the signature file the user needs to add an extra */signature* suffix:

    https://demo.globaleaks.org/gettor/signature

That simple.

# How does it work

When a user requests the special GetTor URL, Tor2web will detect the user's operating system and language, and it will automagically provide the Tor Browser according to that information. 

This feature works for users running Windows, Mac OS X, Android and iOS. In the case of the latter two, the user will be redirected to the corresponding app stores to download Orbot (Android) and Onion Browser (iOS) respectively. 

In any other case, an error message will be shown to the user, explaining where else to download Tor Browser.

Those are the functional specifications:
  This ticket is to provide Tor Browser Bundle download file from Tor2web static URL, such as /GetTor .

  Nowdays downloading Tor is problematic, either in terms of usability, either in terms of accessibility of torproject.org from countries that apply censorship.

  For that purpose we are going to implement the GetTor functionality on Tor2web, that will directly serve the latest stable TorBrowserBundle for the user language.

  The TorBrowser will be served only for Windows and Mac OS X, where Desktop users are.

If the user language is not available from the ones supported by Tor, it shall default to English.

The /GetTor should detect if the user is already using Tor Browser Bundle and, in such care, redirect him to the TorProject download page.

The /GetTor should detect if the user is on iPhone and, in such case, redirect him to the OnionBrowser AppStore page.

The /GetTor should detect if the user is on Adroid and, in such case, redirect him to the OrBot Google Store page.

If the operating system is unknown, it shall provide an html or text file, saying that it cannot detect the user operating system, suggesting to manually access the torproject.org download web page (edge-case are not managed).

The latests version must be known/detected from https://www.torproject.org/projects/torbrowser/RecommendedTBBVersions .

The file should be served to the end-user in a "streaming way", by avoiding buffering the download in Tor2web, as it would delay the Download window on the end-user side.

Whenever a specific version has been already downloaded, a cached copy must be kept on a Tor2web cache directory.
```

# Requirements

GetTor feature is integrated in Tor2web since version 3.1.19 and it's enabled by default. To verify if the GetTor feature is enabled in a Tor2web instance, check that the Tor2web configuration has the following information:

    disable_gettor = False

To disable it, just set disable_gettor option to True.

Please note that the Tor Browser files served to the users are hosted on the Tor2web instance itself, and are automatically updated every time a new version of Tor Browser is released. 

This means an approximate disk space requirement is 2GB.

# Acknowledgements

GetTor feature for Tor2web has been developed thanks to discussions with Amnesty International, whom supported the research on this field, and integrated in collaboration with [ilv](https://github.com/ilv/gettor), who works on Tor Project's [GetTor](https://www.torproject.org/projects/gettor.html), a similar initiative which main goal is to provide alternative methods to download Tor Browser, specially for people who live in highly censored places.

The tickets related to GetTor feature are [168](https://github.com/globaleaks/Tor2web/issues/168) and [202](https://github.com/globaleaks/Tor2web/issues/202).