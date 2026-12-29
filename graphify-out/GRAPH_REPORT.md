# Graph Report - flutter_qq_ads  (2026-11-30)

## Corpus Check
- 113 files · ~23,176 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 43 file(s) not represented in the graph (top: (none) 11, .xml 9, .properties 4)
- WARNING: 43 of 188 files seen (23%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 1134 nodes · 2008 edges · 77 communities (48 shown, 29 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 74 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `ee6ebbe5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- AdNativeView
- .sendEvent
- FAQAdBannerView
- android.content.Context
- flutter_qq_ads
- FAQAdNativeView
- native_ad_data.dart
- pubspec.yaml
- FAQInterstitialPage
- package:flutter_qq_ads/flutter_qq_ads.dart
- flutter.yml
- FeedAdLoad
- FlutterQqAdsPlugin.h
- example/pubspec.yaml
- flutter_qq_ads_platform_interface.dart
- FAQSplashPage
- NativeAdLoad
- flutter_qq_ads 自渲染图文广告设计
- InterstitialPage.java
- AdSplashActivity.java
- AdEvent
- ad_native_widget.dart
- flutter_qq_ads.dart
- FlutterQqAdsPlugin
- steps
- flutter_qq_ads_method_channel.dart
- AdFeedView.java
- PluginDelegate
- lib/feed_page.dart
- FAQFeedAdLoad
- FAQRewardVideoPage
- ad_feed_widget.dart
- FlutterQqAdsPlugin
- ad_banner_widget.dart
- FAQBaseAdPage
- pages/home_page.dart
- lib/home_page.dart
- package:flutter/material.dart
- pages/feed_page.dart
- native_page.dart
- ad_event_action.dart
- `flutter_qq_ads` 代理协作指南
- StatefulWidget
- State
- main.dart
- FAQNativeAdLoad
- FAQNativeAdManager
- AdErrorEvent
- ad_event.dart
- flutter_qq_ads_test.dart
- FAQBaseAdPage.h
- FAQAdErrorEvent
- FAQAdEvent
- FAQAdRewardEvent
- handle_new_rx_page
- .loadNativeAd
- Native Ad Implementation Plan
- Android 设计
- Override
- dart:io
- flutter_qq_ads_example
- MainActivity.java
- FlutterQqAdsPlatform
- native_ad_style.dart

## God Nodes (most connected - your core abstractions)
1. `AdNativeView` - 50 edges
2. `FAQAdNativeView` - 45 edges
3. `PluginDelegate` - 40 edges
4. `FAQInterstitialPage` - 28 edges
5. `FlutterQqAdsPlugin` - 26 edges
6. `InterstitialPage` - 25 edges
7. `UIUtils` - 22 edges
8. `FAQAdBannerView` - 22 edges
9. `FAQBaseAdPage` - 22 edges
10. `FAQSplashPage` - 21 edges

## Surprising Connections (you probably didn't know these)
- `事件回调` --references--> `AdEventAction`  [INFERRED]
  README.md → android/src/main/java/com/zero/flutter_qq_ads/event/AdEventAction.java
- `向后兼容策略` --references--> `FeedAdManager`  [INFERRED]
  docs/superpowers/specs/2026-04-16-native-ad-design.md → android/src/main/java/com/zero/flutter_qq_ads/load/FeedAdManager.java
- `缓存管理` --references--> `NativeAdManager`  [INFERRED]
  docs/superpowers/specs/2026-04-16-native-ad-design.md → android/src/main/java/com/zero/flutter_qq_ads/load/NativeAdManager.java
- `FlutterQqAdsPlugin` --references--> `PluginDelegate`  [EXTRACTED]
  android/src/main/java/com/zero/flutter_qq_ads/FlutterQqAdsPlugin.java → android/src/main/java/com/zero/flutter_qq_ads/PluginDelegate.java
- `AdBannerView` --references--> `PluginDelegate`  [EXTRACTED]
  android/src/main/java/com/zero/flutter_qq_ads/page/AdBannerView.java → android/src/main/java/com/zero/flutter_qq_ads/PluginDelegate.java

## Import Cycles
- None detected.

## Communities (77 total, 29 thin omitted)

### Community 0 - "AdNativeView"
Cohesion: 0.10
Nodes (4): AdNativeView, NativeADEventListener, Runnable, Runnable

### Community 1 - ".sendEvent"
Cohesion: 0.08
Nodes (4): AdBannerView, BaseAdPage, InterstitialPage, RewardVideoPage

### Community 2 - "FAQAdBannerView"
Cohesion: 0.06
Nodes (26): +registerWithRegistrar, FAQAdBannerView, -initWithFrameviewIdentifierargumentsbinaryMessengerplugin, -loadAd, -unifiedBannerViewClicked, -unifiedBannerViewDidDismissFullScreenModal, -unifiedBannerViewDidLoad, -unifiedBannerViewDidPresentFullScreenModal (+18 more)

### Community 4 - "flutter_qq_ads"
Cohesion: 0.05
Nodes (39): 2.9.6, Unreleased, Android, API 概览, Banner 广告, flutter_qq_ads, iOS, iOS 无法请求 IDFA (+31 more)

### Community 5 - "FAQAdNativeView"
Cohesion: 0.11
Nodes (27): FAQAdNativeView, -buildBadgeRow, -buildBannerOnlyImageLayoutInView, -buildHeadershowIconcompactText, -buildHorizontalListLayoutInView, -buildImageTextDownloadLayoutInView, -buildVerticalListLayoutInView, -buildWideStripLayoutInView (+19 more)

### Community 6 - "native_ad_data.dart"
Cohesion: 0.06
Nodes (30): AdErrorEvent, errCode, errMsg, fromJson, hanleAdEvent, OnAdEventListener, AdRewardEvent, customData (+22 more)

### Community 7 - "pubspec.yaml"
Cohesion: 0.07
Nodes (27): package, pluginClass, dependencies, flutter, plugin_platform_interface, description, dev_dependencies, flutter_test (+19 more)

### Community 8 - "FAQInterstitialPage"
Cohesion: 0.10
Nodes (21): FAQInterstitialPage, -dealloc, -loadAd, -setOption, -unifiedInterstitialAdDidDismissFullScreenModal, -unifiedInterstitialAdDidPresentFullScreenModal, -unifiedInterstitialAdDidRewardEffectiveinfo, -unifiedInterstitialAdWillDismissFullScreenModal (+13 more)

### Community 9 - "package:flutter_qq_ads/flutter_qq_ads.dart"
Cohesion: 0.12
Nodes (16): BannerPage, _BannerPageState, build, createState, build, createState, InterstitialPage, showInterstitialAd (+8 more)

### Community 10 - "flutter.yml"
Cohesion: 0.09
Nodes (17): AppDelegate, -applicationdidFinishLaunchingWithOptions, runs-on, steps, jobs, build, name, on (+9 more)

### Community 11 - "FeedAdLoad"
Cohesion: 0.19
Nodes (3): FeedAdLoad, FeedAdManager, 向后兼容策略

### Community 12 - "FlutterQqAdsPlugin.h"
Cohesion: 0.13
Nodes (5): FAQFeedAdManager, -getAd, -putAdvalue, -removeAd, +share

### Community 13 - "example/pubspec.yaml"
Cohesion: 0.10
Nodes (19): dependencies, cupertino_icons, flutter, flutter_qq_ads, loadany, description, dev_dependencies, flutter_test (+11 more)

### Community 14 - "flutter_qq_ads_platform_interface.dart"
Cohesion: 0.10
Nodes (14): clearFeedAd, clearNativeAd, getPlatformVersion, initAd, _instance, loadFeedAd, loadNativeAd, onEventListener (+6 more)

### Community 15 - "FAQSplashPage"
Cohesion: 0.12
Nodes (14): FAQSplashPage, -loadAd, -splashAdApplicationWillEnterBackground, -splashAdClicked, -splashAdClosed, -splashAdDidDismissFullScreenModal, -splashAdDidLoad, -splashAdDidPresentFullScreenModal (+6 more)

### Community 17 - "flutter_qq_ads 自渲染图文广告设计"
Cohesion: 0.11
Nodes (18): flutter_qq_ads 自渲染图文广告设计, iOS 设计, NativeAdData 字段, PlatformView 展示层, 事件, 保持不变, 加载层, 实施顺序 (+10 more)

### Community 22 - "ad_native_widget.dart"
Cohesion: 0.12
Nodes (13): adId, build, descMaxLines, descWidth, height, imageHeight, imageRadius, imageWidth (+5 more)

### Community 23 - "flutter_qq_ads.dart"
Cohesion: 0.12
Nodes (11): clearFeedAd, clearNativeAd, FlutterQqAds, initAd, loadFeedAd, loadNativeAd, onEventListener, setPersonalizedState (+3 more)

### Community 24 - "FlutterQqAdsPlugin"
Cohesion: 0.18
Nodes (13): FlutterQqAdsPlugin, -addEvent, -clearFeedAdresult, -clearNativeAdresult, -handleMethodCallresult, -initAdresult, -onCancelWithArguments, -onListenWithArgumentseventSink (+5 more)

### Community 25 - "steps"
Cohesion: 0.12
Nodes (16): runs-on, steps, GITHUB_TOKEN, jobs, create_release, name, on, push (+8 more)

### Community 26 - "flutter_qq_ads_method_channel.dart"
Cohesion: 0.12
Nodes (14): clearFeedAd, clearNativeAd, eventChannel, getPlatformVersion, initAd, loadFeedAd, loadNativeAd, methodChannel (+6 more)

### Community 29 - "lib/feed_page.dart"
Cohesion: 0.12
Nodes (13): build, clearFeedAd, createState, dispose, feedAdList, feedList, getFeedAdList, getFeedList (+5 more)

### Community 30 - "FAQFeedAdLoad"
Cohesion: 0.17
Nodes (12): -loadFeedAdresult, FAQFeedAdLoad, -loadAd, -loadFeedAdListresulteventSink, -nativeExpressAdFailToLoaderror, -nativeExpressAdSuccessToLoadviews, -nativeExpressAdViewClicked, -nativeExpressAdViewClosed (+4 more)

### Community 31 - "FAQRewardVideoPage"
Cohesion: 0.15
Nodes (10): FAQRewardVideoPage, -gdt_rewardVideoAdDidClicked, -gdt_rewardVideoAdDidClose, -gdt_rewardVideoAdDidExposed, -gdt_rewardVideoAddidFailWithError, -gdt_rewardVideoAdDidLoad, -gdt_rewardVideoAdDidPlayFinish, -gdt_rewardVideoAdVideoDidLoad (+2 more)

### Community 32 - "ad_feed_widget.dart"
Cohesion: 0.14
Nodes (11): AdFeedWidget, _AdFeedWidgetState, build, createState, creationParams, height, initState, posId (+3 more)

### Community 35 - "ad_banner_widget.dart"
Cohesion: 0.15
Nodes (11): AdBannerWidget, _AdBannerWidgetState, build, createState, creationParams, height, initState, interval (+3 more)

### Community 36 - "FAQBaseAdPage"
Cohesion: 0.19
Nodes (8): -toMap, FAQBaseAdPage, -addAdEvent, -loadAd, -sendErrorEventwithErrMsg, -sendEvent, -sendEventAction, -showAdeventSink

### Community 38 - "pages/home_page.dart"
Cohesion: 0.17
Nodes (5): build, createState, initState, requestIDFA, setPersonalizedAd

### Community 39 - "lib/home_page.dart"
Cohesion: 0.17
Nodes (10): _adEvent, createState, initState, requestIDFA, _result, setAdEvent, setPersonalizedAd, showInterstitialAd (+2 more)

### Community 40 - "package:flutter/material.dart"
Cohesion: 0.17
Nodes (5): build, pushPage, pushProPage, kDivider, buildAppBar

### Community 41 - "pages/feed_page.dart"
Cohesion: 0.17
Nodes (10): build, clearFeedAd, createState, dispose, feedAdList, feedList, getFeedAdList, getFeedList (+2 more)

### Community 42 - "native_page.dart"
Cohesion: 0.18
Nodes (10): build, _clearAds, createState, dispose, initState, _loadAds, _loading, _nativeAds (+2 more)

### Community 43 - "ad_event_action.dart"
Cohesion: 0.17
Nodes (10): AdEventAction, onAdClicked, onAdClosed, onAdComplete, onAdError, onAdExposure, onAdLoaded, onAdPresent (+2 more)

### Community 44 - "`flutter_qq_ads` 代理协作指南"
Cohesion: 0.18
Nodes (10): 0. 项目级强制规则, 1. 项目概览, 2. 目录与职责, 3. API 与跨平台修改流程, 4. Android 约定, 5. iOS 约定, 6. 测试与验证, 7. 版本与发布 (+2 more)

### Community 45 - "StatefulWidget"
Cohesion: 0.20
Nodes (9): FeedPage, HomePage, FeedPage, HomePage, build, createState, ProPage, _ProPageState (+1 more)

### Community 46 - "State"
Cohesion: 0.22
Nodes (6): _FeedPageState, _HomePageState, _FeedPageState, _HomePageState, _InterstitialPageState, _RewardVideoPageState

### Community 47 - "main.dart"
Cohesion: 0.20
Nodes (8): build, createState, init, main, MyApp, _MyAppState, result, setAdEvent

### Community 48 - "FAQNativeAdLoad"
Cohesion: 0.27
Nodes (6): -loadNativeAdresult, FAQNativeAdLoad, -gdt_unifiedNativeAdLoadederror, -loadAd, -loadNativeAdListresulteventSink, -nativeMapad

### Community 49 - "FAQNativeAdManager"
Cohesion: 0.24
Nodes (6): FAQNativeAdManager, -getAd, -init, -putAdvalue, -removeAd, +share

### Community 51 - "ad_event.dart"
Cohesion: 0.25
Nodes (4): AdEvent, adId, action, fromJson

### Community 52 - "flutter_qq_ads_test.dart"
Cohesion: 0.25
Nodes (3): main, channel, main

### Community 54 - "FAQAdErrorEvent"
Cohesion: 0.29
Nodes (3): FAQAdErrorEvent, -initWithAdIderrCodeerrMsg, -toMap

### Community 55 - "FAQAdEvent"
Cohesion: 0.25
Nodes (5): FAQAdEvent, -initWithAdIdandAction, -gdt_unifiedNativeAdViewClosed, -gdt_unifiedNativeAdViewDidClick, -gdt_unifiedNativeAdViewWillExpose

### Community 56 - "FAQAdRewardEvent"
Cohesion: 0.29
Nodes (4): FAQAdRewardEvent, -initWithAdIdtransIdcustomDatauserId, -toMap, -gdt_rewardVideoAdDidRewardEffectiveinfo

### Community 58 - ".loadNativeAd"
Cohesion: 0.40
Nodes (4): Flutter 层设计, 使用模式, 数据与渲染职责, 背景

### Community 59 - "Native Ad Implementation Plan"
Cohesion: 0.33
Nodes (5): Native Ad Implementation Plan, Task 1: Lock Dart API And Widget Surface, Task 2: Add Android Native Ad Loader And PlatformView, Task 3: Add iOS Native Ad Loader And PlatformView, Task 4: Document And Demonstrate The New Flow

### Community 60 - "Android 设计"
Cohesion: 0.33
Nodes (6): Android 设计, PlatformView 展示层, 事件, 加载层, 图文样式处理, 缓存管理

### Community 63 - "flutter_qq_ads_example"
Cohesion: 0.50
Nodes (3): flutter_qq_ads_example, 支持开源, 联系作者

## Knowledge Gaps
- **247 isolated node(s):** `-applicationdidFinishLaunchingWithOptions`, `AdsConfig`, `feedList`, `feedAdList`, `loadStatus` (+242 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 507 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **29 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `AdEventAction` connect `InterstitialPage.java` to `AdNativeView.java`, `flutter_qq_ads`, `PluginDelegate.java`, `AdSplashActivity.java`, `AdFeedView.java`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **What connects `-applicationdidFinishLaunchingWithOptions`, `AdsConfig`, `feedList` to the rest of the system?**
  _247 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `AdNativeView` be split into smaller, more focused modules?**
  _Cohesion score 0.09523809523809523 - nodes in this community are weakly interconnected._
- **Why does `PluginDelegate` connect `PluginDelegate` to `.sendEvent`, `FlutterQqAdsPlugin`, `AdNativeView.java`, `android.content.Context`, `PluginDelegate.java`, `AdErrorEvent`, `InterstitialPage.java`, `AdSplashActivity.java`, `io.flutter.plugin.common.MethodCall`, `AdEvent`, `.loadNativeAd`, `AdFeedView.java`, `Override`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **Should `.sendEvent` be split into smaller, more focused modules?**
  _Cohesion score 0.07617051013277429 - nodes in this community are weakly interconnected._
- **Why does `AdNativeView` connect `AdNativeView` to `AdNativeView.java`, `.sendEvent`, `android.content.Context`, `NativeAdLoad`, `AdFeedView.java`?**
  _High betweenness centrality (0.042) - this node is a cross-community bridge._
- **Should `FAQAdBannerView` be split into smaller, more focused modules?**
  _Cohesion score 0.05656565656565657 - nodes in this community are weakly interconnected._