# Translator Package

A non-visual Lazarus / Free Pascal package that wraps machine translation engines, language detection, and configuration loading for host applications.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Build with: Lazarus](https://img.shields.io/badge/Build_with-Lazarus-blueviolet)](https://www.lazarus-ide.org/)
[![Platform: Windows Linux](https://img.shields.io/badge/Platform-Windows_Linux-yellow)](#)

## What is it?

The Translator Package is a Lazarus / Free Pascal library that provides the building blocks for embedding machine translation into host applications. The central artifact is the TTranslate component, a non-visual TComponent that sends text to an HTTP translation service, processes the returned content, performs offline language detection, and keeps a persistent translation history. Optional components extend the package with a PascalScript runner, terminology and language data, a history search dialog, and configuration file management.

## Requirements

- **Lazarus** (tested with 4.8) / **Free Pascal Compiler** 3.2.2 or newer.
- **LCL** – included with Lazarus.
- **IDEIntf** – included with Lazarus.
- **[Helpers](https://github.com/plainlib/helpers)** – common utility units used by the spell-checker (available in plainlib).
- **[Toolkit](https://github.com/plainlib/toolkit)** – general-purpose utility classes (available in plainlib).

## Full Description

### Overview

The package is implemented for Lazarus 4.8 and Free Pascal 3.2.2 and is distributed as a RunAndDesignTime package. Its purpose is to expose translation capabilities as reusable components rather than as a standalone application. Host applications integrate the components directly into their own forms or code.

The implementation is organized into the following units:

- `Translate.pas` provides the core translation component and the translation thread.
- `LangDetect.pas` provides the offline language detection engine.
- `ScriptRunner.pas` provides the PascalScript execution wrapper.
- `Languages.pas` provides the language, currency and unit catalogs.
- `TranslateHistory.pas` provides the persistent history manager.
- `FormSearch.pas` provides the history search dialog.
- `FormConfig.pas` provides the configuration editor dialog.
- `ConfigManager.pas` provides configuration file management.
- `TranslatorRegister.pas` provides component registration.

Supporting data include language profiles, currency and unit dictionaries, resource files, and translation templates.

### Core Component: TTranslate

`TTranslate` inherits from `TCustomTranslate`, which inherits from `TComponent`. The component is non-visual and can be placed on a form in the Lazarus IDE or instantiated directly in code.

#### Translation Lifecycle

The component offers three translation paths. The `Translate` method executes the configured request and returns the processed result. The `TranslateSync` method runs a translation on a background thread and waits for completion while processing messages. The `TranslateAsync` method starts a background translation and does not wait.

The lifecycle events are:

- `OnTranslateStart` fires before the translation request starts.
- `OnTranslateComplete` fires on success and provides the translated text.
- `OnTranslateFinish` fires when the operation ends, including cancel and error cases.
- `OnGetParameter` fires when the service needs a user-supplied parameter.
- `OnLanguageDetected` fires when detection proposes a language change.
- `OnChange` fires when a designer-visible property changes.

#### Request Execution: GET and POST

The transport layer is implemented with the `TNetwork` HTTP helper. The `WebMethod` property selects between `wmGet` and `wmPost`. For POST, the `PostData` property holds the request body.

- `Get(ReturnHeaders: boolean = False)` performs the HTTP GET request and returns the response body, or headers plus body when `ReturnHeaders` is true.
- `Post(ReturnHeaders: boolean = False)` performs the HTTP POST request and returns the response body, or headers plus body when `ReturnHeaders` is true.

The request is assembled from the URL, headers, user agent, content type, accept type, text encoding flag, maximum length, cookies, proxy and timeouts.

Proxy handling is performed through the nested `Proxy` property (`TTranslateProxy`) and the top-level `AllowProxy` flag. Timeouts are configured through the nested `Timeout` property (`TTranslateTimeout`) with connection and request timeouts measured in milliseconds.

#### Parameter Handling

Before sending, the component builds a parameter collection. User parameters supplied by the host via `UserParameters` are applied. Custom parameters from `CustomParameters` are applied. The `text` parameter receives the source text, optionally truncated by `MaxLength`. The `source` parameter receives the source language code, unless it is the special `empty` code. The `target` parameter receives the target language code. `timestamp`, `random` and `rand`/`randN` parameters are generated. Initial request parameters from `InitParameters` are extracted via regular expressions after the initial live time has elapsed.

Parameter substitution into URL and POST data is performed by `SetParameters`, which replaces `{name}` placeholders. Parameter encoding is controlled by `EncodeCustomParameters`.

#### Response Processing

The response is processed by `ParseResponse`, which supports plain text responses, templated responses using `{parameter}` placeholders, regular expression based extraction, JSON pointer based extraction through `ParseJsonByPointer`, and automatic JSON formatting when the response resembles JSON.

After processing, `CleanTranslatedText` replaces `<br>` and HTML entities with actual characters only when they were absent in the source text. When truncation occurred, an ellipsis is appended.

#### Threading Model

Translations run on `TTranslateThread`, a `TThread` descendant. The thread performs language detection first when enabled, then executes the translation. Results are delivered through the result pointer and completion callbacks. `IsTranslating` reports whether a translation is currently running, and `CancelTranslate` cancels the active operation.

### Language Detection

Detection settings are grouped under the nested `Detect` property of type `TDetectSettings`. The settings include `Enabled`, `AutoApply`, `AllowProxy`, `ConfigFile`, `BuiltinDetect`, `AutoSwap`, `SmartSwap`, `SmartHard`, `PrimaryLanguage` and `SecondaryLanguage`.

The detection result record carries the detected language, the previous and new source and target codes, the proposed action and whether the result was applied.

### Script Runner

The `TScriptRunner` component wraps a PascalScript engine. Scripts are loaded with `LoadScript`, compiled with `Compile`, and executed with `Execute`. Input parameters are supplied through the `Params` string list as `name=value` pairs and are read inside scripts with `GetParam`. Output values are stored with `SetOutput` and collected into the `OutputList` string list.

### Translation History

The history subsystem is enabled through the nested `History` property of type `THistorySettings`. The manager supports lazy and full loading modes, a configurable maximum item count and a persistent file format.

### Search Form

The package includes a built-in history search dialog created through `ShowSearchForm`. The dialog uses a debounced filter edit, a string grid, a background search thread and a status bar.

### Configuration Manager and Config Editor

The `TCustomConfigManager` manages collections of translation service INI files. The manager scans configured directories, fills a target menu, and supports editor integration through `TfrmConfig`. Proxy access can be restricted per configuration file through the proxied configs list.

### Terminology Data

The `TLanguages` static class provides access to built-in language, currency and unit catalogs, including flag bitmaps and display name resolution.

### Events Reference

The component raises the following events:

- `OnChange` - designer-visible property changed.
- `OnTranslateStart` - before translation request starts.
- `OnTranslateComplete` - on success with translated text.
- `OnTranslateFinish` - always when operation ends, including cancel and errors.
- `OnGetParameter` - when service needs user-supplied parameter.
- `OnLanguageDetected` - when detection proposes a language change.
- `OnHistoryItem` - when current history entry changes.
- `OnHistoryChanged` - when history content or position changes.
- `OnHistoryItemActivated` - after history entry activation from search form.
- `OnHistoryTruncateQuery` - before forward history is dropped.

### Summary Tables

#### Component Properties

| Property | Type | Description | Default |
|---|---|---|---|
| ConfigFile | string | Path to the INI file with the service configuration; loads INI content immediately when set. | empty |
| SourceLanguage | string | Source language code; overrides the INI value when not empty. | en |
| TargetLanguage | string | Target language code; overrides the INI value when not empty. | from language catalog |
| AllowProxy | boolean | Allows this service instance to use the proxy. | True |
| Detect | TDetectSettings | Nested language detection settings. | - |
| History | THistorySettings | Nested history storage settings. | - |
| Proxy | TTranslateProxy | Nested proxy settings. | - |
| Timeout | TTranslateTimeout | Nested connection and request timeouts. | - |
| SearchPosition | TTranslateSearchPosition | Nested search form window position. | - |
| TextToTranslate | string | Text submitted for translation. | empty |
| ServiceName | string | Service identifier used in configuration. | default |
| ServiceVisible | boolean | Whether the service is visible. | True |
| ServiceAutoSwap | boolean | Whether automatic language swap is enabled. | False |
| ServiceRealTime | boolean | Whether real-time translation is enabled. | False |
| ServiceOnlyButton | boolean | Whether translation is exposed only by button. | False |
| ServiceProxy | boolean | Whether the service may use the proxy. | True |
| WebMethod | TWebMethod | HTTP method used, GET or POST. | wmGet |
| Url | string | Translation service endpoint. | empty |
| MaxLength | integer | Maximum text length before truncation. | 0 |
| EncodeText | boolean | Encodes the text parameter. | True |
| ContentType | string | Request content type. | application/json |
| PostData | string | Request body for POST. | empty |
| Accept | string | Accepted response content type. | application/json |
| JsonPointer | string | JSON pointer for response extraction. | /0/*/0 |
| ScriptParameters | TStringList | PascalScript parameters. | - |
| ScriptResponse | TStringList | PascalScript response handler. | - |
| CustomParameters | TStringList | Custom parameter list. | - |
| Languages | TStringList | Source language mappings. | - |
| LangType | TLangType | Value type such as language, currency or unit. | vtLanguage |

#### Component Methods

| Method | Parameters | Description |
|---|---|---|
| Clear | - | Clears service-level settings. |
| AbortRequest | - | Aborts all active HTTP requests. |
| ExecuteParametersScript | - | Runs PascalScript from ScriptParameters and writes outputs back. |
| ExecuteResponseScript | Response | Runs PascalScript from ScriptResponse and replaces the response. |
| GetParameters | Data | Builds parameter values from user, custom, init and script sources. |
| SetParameters | Data, IncludeSet | Substitutes `{name}` placeholders in URL or POST data. |
| SetParametersList | Strings | Assigns a parameter list such as headers. |
| GetInit | - | Performs the initial request and returns the response. |
| Get | ReturnHeaders | Performs HTTP GET and returns body or headers plus body. |
| Post | ReturnHeaders | Performs HTTP POST and returns body or headers plus body. |
| ParseJsonByPointer | JsonStr, JsonPointer | Extracts a value from JSON by pointer. |
| ParseResponse | Content | Parses response content with templates, regex, JSON pointer or JSON. |
| CleanTranslatedText | OriginalText, TranslatedText | Replaces `<br>` and HTML entities only when absent in source. |
| Translate | - | Performs GET or POST and processes the response. |
| TranslateSync | AText, ADetectLanguage, AAddToHistory | Translates synchronously on a background thread. |
| TranslateAsync | AText, ADetectLanguage, AAddToHistory | Starts asynchronous translation. |
| IsTranslating | - | Reports whether a translation is running. |
| CancelTranslate | - | Cancels the active translation. |
| DetectLanguage | AText, ACurrentLang, MinConfidence, AAllowedLangs, ASampleSize | Detects language via the safe detector. |
| NormalizeLanguageCode | ACode | Maps deprecated or aliased codes to canonical codes. |
| LoadDetectProfiles | - | Loads built-in detection profiles. |
| UnloadDetectProfiles | - | Releases built-in detection profiles. |
| SaveIniSettings | AFileName | Saves component settings to an INI file. |
| LoadIniSettings | AFileName | Loads component settings from an INI file. |

#### Component Events

| Event | Signature | Fired When | Description |
|---|---|---|---|
| OnChange | TNotifyEvent | Designer-visible property changes | Notifies about designer-visible property changes. |
| OnTranslateStart | TNotifyEvent | Before translation request starts | Fired before the translation request starts. |
| OnTranslateComplete | TTranslateNotify | On success | Fired on success with translated text. |
| OnTranslateFinish | TNotifyEvent | Operation ends | Fired always when the operation ends, including cancel and errors. |
| OnGetParameter | TGetParameterEvent | Service requests user value | Fired when the service needs a user-supplied parameter value. |
| OnLanguageDetected | TLanguageDetectEvent | Detection proposes change | Fired when detection proposes a language change; caller applies it. |
| OnHistoryItem | THistoryItemEvent | History entry changes | Fired when current history entry changes. |
| OnHistoryChanged | TNotifyEvent | History content or position changes | Fired whenever history content or position changes. |
| OnHistoryItemActivated | THistoryItemActivatedEvent | History entry activated | Fired after search form activates an entry. |
| OnHistoryTruncateQuery | THistoryTruncateQueryEvent | Before truncation | Fired before forward history is dropped; host may cancel. |

### Component Relationship Diagram

```mermaid
flowchart TD
    Host[Host Application] --> TTranslate
    TTranslate -->|HTTP| TNetwork[TNetwork.WebRequest]
    TTranslate -->|Detection| TLangDetect
    TTranslate -->|Scripts| TScriptRunner
    TTranslate -->|History| THistoryManager
    TTranslate -->|Detect engine| TDetectEngine
    TTranslate -->|UI| TFrmSearch
    TConfigManager[TCustomConfigManager] --> TTranslate
    TConfigManager --> TfrmConfig
    TfrmConfig --> TTranslate
```

---

*Translator Package © 2026 by Alexander Tverskoy*
*Licensed under the MIT License – see the individual source files for details.*