# Welcome to the test wiki!

## TODO
1. [x] upgrade to vue cli 4
2. [] Use storybook
3. [] Use Design Tokens https://github.com/viljamis/vue-design-system
5. [x] Use MomentJS https://momentjs.com/docs/#/parsing/special-formats/
6. [] Better debug logs using https://github.com/visionmedia/debug
7. [] Dockerize, CI, CD, 
8. [] $emit override
9. [] aria support, 
- https://medium.com/@emilymears/getting-started-with-web-accessibility-2c7632c3a8bd
- https://vanseodesign.com/web-design/five-rules-aria-html/
- https://medium.com/@emilymears/getting-started-with-web-accessibility-in-vue-17e2c4ea0842
10. [] l10n support
- https://kazupon.github.io/vue-i18n/introduction.html#sponsors
- https://www.codeandweb.com/babeledit/tutorials/how-to-translate-your-vue-app-with-vue-i18n
- https://github.com/dobromir-hristov/vue-i18n-starter/tree/master/src
- https://medium.com/hypefactors/add-i18n-and-manage-translations-of-a-vue-js-powered-website-73b4511ca69c
11. [] axios, 
12. [] idle activity checker
13. [] common remind function,
14. [x] snackbarportal - toast service
15. [x] ~~use prettierrc~~ : dint like it, conflicts with vue style guide, requires vscode plugin additional.
16. [] Enable and use Gitlab Pages
17. [] Use Google Analytics
18. [] https://www.contributor-covenant.org/
19. [x] Use ThreeJS - Vibe Animation

## Vue vs React
1. https://dev.to/vincentntang/learning-vue-as-a-react-developer-385l
2. https://www.quora.com/Has-any-ReactJS-developer-learned-Vue-js-What-s-your-experience
3. Github stars. Vue > React
4. Github usedby. React > Vue

## Project Management
1. [Github](https://github.com/)
- Solution: Cloud, On-Premise (Enterprise - paid)
- Features: Issues, Labels, Milestones, Projects, PR, Wiki, Gists, Organizations
- Love this. Must use Issues and Projects especially.
- Excellent video => https://www.youtube.com/watch?v=ff5cBkPg-bQ
- [] Need to check Organizations
2. [Zenhub](https://www.zenhub.com/)
- Solution: On-Premise (Enterprise - paid)
- Integrates with Github (Enterprise) 
- Extends Github with better Agile Project Management features
3. [Gitlab](https://gitlab.com/)
- Solution: Cloud, On-Premise (Enterprise - paid), On-Premise (Community Edition - free)
- Like subgrouping in this which is not in Github.
- UI is different than Github. Not so intuitive like Github.
- Considering CE it's free, its more than good enough.
- Has Issues, Labels, PR, Wiki, Snippets
- [] Need to check Milestones, Projects
4. Workflow Strategies
- Git: VCS that lets you create, destroy and combine branches with minimal effort.
- Github Flow: (for simple workflow)
- * Relies on short-lived branches.
- * 1 `master` branch where all released work lives.
- * Create temporary `feature` branches where new development takes place.
- * When changes are ready for review, open a PR and discuss them.
- * When changes are approved, merge `feature` branch into `master` and delete `feature` branch. 
- Git Flow: (for complex and robust workflow)
- * Relies on long-lived branches.
- * Simultaneously developing new features while supporting current releases.
- * 2 Primary branches: `master` and `develop`.
- * `master` branch always reflects production-ready state of the software.
- * `develop` branch reflects latest development for the next release.
- * Temporary Supporting branches for other purposes: `feature`, `release`, `hotfix`
- * `feature` branches work like in Github Flow.
- * `release` branches help you prepare the work on develop, that will be included in the next release version.
- * `hotfix` branches let you make critical changes to the master branch without impeding work on develop or the next 
release.
- * Developers create `feature` branches off of the `develop` branch and merge them back into `develop` when features are ready.
- * When it is time to make a new production release you'll make a decision about which new features will be included in it.
- * At that point in the `develop` branch, you start a `release` branch.
- * This allows work to continue on `develop` without disrupting the preparations for releasing the new features to production.
- * You may find that there are a few bugs to fix before releasing.
- * It's ok to add the work to the `release` branch. Avoid adding new big features to existing `release` branch.
- * When the release is ready, merge the `release` branch into `master` and tag it with a version number.
- * Github recognizes tags in your project and lets you easily create `releases` from them.
- * Now, all of the work that you merged into `develop`, prior to the `release` branch, is available in production as part of the newest release.
- * You can safely merge any bug fixes in the `release` branch back into develop and then delete the `release` branch.
- * Suppose a critical bug arises in production, you can create a `hotfix` branch off of master to address the bug immediately while planned work continues on develop.
- * When the bug is fixed you can merge the `hotfix` branch into master, tag the work and create a new release.
- * You'll also want to merge the `hotfix` branch back into develop or to the next `release` branch if one currently exists.

## DevOps
1. https://www.edureka.co/blog/devops-roles-which-is-your-dream/
2. https://www.edureka.co/blog/devops-vs-agile-everything-you-need-to-know/

## CSS Rainbow Border:<br>
border: 10px solid white;<br>
border-image: linear-gradient(90deg, #00C0FF 0%, #FFCF00 49%, #FC4F4F 100%) 10% stretch;<br>

## Backgrounds:<br>
background-color: #191919;<br>

## Images:<br>
https://is3-ssl.mzstatic.com/image/thumb/Purple118/v4/a4/b2/04/a4b2045f-26d4-5d9e-caea-f4d427dec52c/App_Icon_-_Small-marketing.lsr/2109x0w.jpg

## electron search results
--prune=false<br>
--package-manager=yarn<br>
build.dereference=true<br>
https://github.com/electron-userland/electron-builder/issues/675<br>
https://github.com/electron-userland/electron-builder/issues/1539<br>
app.commandLine.appendSwitch('js-flags', '--max-old-space-size=4096')<br>
http://www.nvidia.com/download/driverResults.aspx/126538/en-us<br>
https://github.com/wavebox/waveboxapp/issues/395<br>
https://hackintosher.com/guides/properly-install-nvidia-drivers-high-sierra-10-13/<br>
https://devtalk.nvidia.com/default/topic/1025945/mac-cuda-9-0-driver-fully-compatible-with-macos-high-sierra-10-13-error-quot-update-required-quot-solved-/<br>
https://egpu.io/forums/pro-applications/chrome-browser-not-using-egpu/<br>
–supports-dual-gpus  –ignore-gpu-blacklist  –disable-gpu-driver-bug-workarounds  –use-angle=gl   –enable-gpu-scheduler<br>

https://github.com/rzcoder/node-rsa<br>
https://stackoverflow.com/questions/33837617/node-rsa-errors-when-trying-to-decrypt-message-with-private-key<br>
https://kr.mathworks.com/matlabcentral/answers/99592-can-i-build-a-time-limited-demo-version-of-a-stand-alone-application-using-matlab-compiler?requestedDomain=true<br>

http://hieutran.co/work/daily-ui-challenge/<br>
https://gitlab.com/nozzleman101/electron-boilerplate<br>
https://docs.gitlab.com/ee/raketasks/backup_restore.html#restore-a-previously-created-backup<br>
https://docs.gitlab.com/omnibus/update/README.html<br>
https://about.gitlab.com/update/#ubuntu<br>
https://docs.gitlab.com/omnibus/update/README.html<br>
https://www.youtube.com/watch?v=XLfK_aOWZwU<br>

https://www.scriptol.com/javascript/electron-prompt.php<br>

https://github.com/evolus/pencil/blob/master/.gitlab-ci.yml<br>

https://dev.to/chooyan/understand-the-basic-idea-of-http-based-on-tcp-3i5j<br>
https://codeburst.io/why-you-don-t-need-socket-io-6848f1c871cd
https://codeburst.io/your-perfect-kickstart-to-shell-scripting-857b81c0939b
https://codeburst.io/dev-etiquettes-that-you-must-not-ignore-619e1bb490b8

Must Reads: <br>
https://keithclark.co.uk/articles/ <br>
https://lmgonzalves.github.io/elastic-slider/<br>
https://raw.githubusercontent.com/jaitd/algolab/master/algo_key.jpg<br>
https://www.howtogeek.com/168145/how-to-use-ssh-tunneling/<br>
https://ma.ttias.be/socks-proxy-linux-ssh-bypass-content-filters/<br>
https://dev.to/zduey/how-to-set-up-an-ssh-server-on-a-home-computer<br>
https://markus.oberlehner.net/blog/building-a-parallax-scrolling-effect-component-with-vue/<br>

tv: <br>
https://www.youtube.com/watch?v=G3tUQZ31uI8<br>
https://www.youtube.com/watch?v=UVIs2BZIGaE<br>
https://www.youtube.com/watch?v=_SHjhvtKjwU<br>
https://www.tomsguide.com/us/samsung-tv-settings-guide,review-4663-2.html<br>
https://www.tomsguide.com/us/samsung-tv-settings-guide,review-4663-12.html<br>
https://www.tomsguide.com/us/samsung-tv-settings-guide,review-4663-4.html<br>
https://www.samsung.com/us/support/answer/ANS00061521/<br>
https://help.rakuten.tv/hc/en-gb/articles/115003950169-TV-Plus<br>
https://www.youtube.com/watch?v=YaWnm3Ji34Q<br>
https://www.youtube.com/watch?v=35D19HxF2Rc<br>
https://techcrunch.com/2017/01/09/samsung-rolls-out-new-smart-tv-services-for-sports-music-video-plus-an-updated-mobile-app/<br>
https://news.cheddar.com/cheddar-launches-on-samsungs-tv-plus-c0fa50fbb0a3<br>
https://www.cssmatic.com/box-shadow<br>
rgba(0, 0, 0, 0.25) 0px 10px 13px 0px, 0px 0px 13px -5px rgba(0,0,0,0.3)<br>
https://newinweb.com/2018/09/10/offscreen-canvas/<br>
https://developers.google.com/web/updates/2018/08/offscreen-canvas<br>
https://gist.github.com/ahem/d19ee198565e20c6f5e1bcd8f87b3408<br>
https://developers.google.com/web/updates/2015/07/interact-with-ble-devices-on-the-web<br>
https://codepen.io/DonKarlssonSan/post/particles-in-simplex-noise-flow-field<br>
https://github.com/mrdoob/stats.js/<br>
http://davidscottlyons.com/threejs-intro/#slide-0<br>
https://medium.com/@necsoft/three-js-101-hello-world-part-1-443207b1ebe1<br>
https://medium.com/@necsoft/three-js-101-tools-tips-part-2-b825710a1f60<br>
https://videlais.com/guides-code-art/<br>
http://support.pulse-eight.com/support/solutions/articles/30000027406-cec-client-setup-windows-<br>
https://codepen.io/rachsmith/post/beginning-with-3d-webgl-pt-1-the-scene<br>
https://codepen.io/Mamboleoo/post/tunnel-animation-1#setupScene<br>
https://aerotwist.com/tutorials/getting-started-with-three-js/<br>
https://steemit.com/utopian-io/@clayjohn/learning-3d-graphics-with-three-js-or-dynamic-geometry<br>
http://blog.bongiovi.tw/bubble/<br>
https://stackoverflow.com/questions/1211817/how-to-make-software-expire-on-a-certain-date-on-windows<br>
https://github.com/keygen-sh/basic-example-electron-app<br>
https://github.com/keygen-sh/example-electron-app<br>
https://stackoverflow.com/questions/44708242/is-it-possible-to-create-product-keys-for-my-electron-application<br>

## Good Reads
0. [Inkline is a modern UI/UX Framework for Vue.js](https://github.com/inkline/inkline)
1. [Global Brain Sefirot Vue](https://github.com/globalbrain/sefirot)
2. [TypeScript at Slack](https://slack.engineering/typescript-at-slack-a81307fa288d)
3. [vue-js-create-a-vuex-store-using-typescript](https://egghead.io/lessons/vue-js-create-a-vuex-store-using-typescript)
4. [How to serve your local development application on local network using localhost domain to enable Service Worker, Push Notifications, etc.](https://medium.com/@sayhicoelho/how-to-serve-your-local-development-application-on-local-network-using-localhost-domain-to-enable-4f3c48c79137)
5. [Complete Guide to Test PWA on Desktop](https://superpwa.com/doc/test-pwa-on-desktop/)
6. [Testing your PWA: Progressive Web Application](https://cloudqa.io/testing-your-pwa-progressive-web-application/)

## Git
1. http://reinh.com/blog/2009/03/02/a-git-workflow-for-agile-teams.html
2. https://randyfay.com/content/rebase-workflow-git
3. https://randyfay.com/node/89

## Ads
1. [How to Use UTMs to Track Facebook Ads in Google Analytics](https://blog.tryadhawk.com/facebook-ads/facebook-utm-tracking-for-google-analytics/)

## Vue
1. [news.vuejs.org](https://news.vuejs.org/)
2. [vuedose.tips](https://vuedose.tips/tips/improve-performance-on-large-lists-in-vue-js)
3. [vue-community.org](https://vue-community.org/guide/)

## Lerna
1. https://github.com/amaurymartiny/cra-lerna-electron
2. https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/guide.html#native-modules
3. https://blog.angularindepth.com/release-management-in-angular-with-lerna-21b4ab417c59
4. https://github.com/vuejs/vue-next
5. https://github.com/vuejs/vue/blob/dev/package.json
6. https://medium.com/@askjkrishna/scaffolding-a-project-using-lerna-and-lerna-changelog-cad6156f6f36
7. https://michaljanaszek.com/blog/lerna-conventional-commits#configureCommitlint
8. https://samhogy.co.uk/2018/08/lerna-independent-mode-with-semver.html
9. https://www.conventionalcommits.org/en/v1.0.0/

## Jekyll
https://pmarsceill.github.io/just-the-docs/docs/ui-components<br>

## Gitlab
https://github.com/a-hurst/Installation-guide-for-GitLab-on-OS-X<br>

## temp
1. https://codepen.io/tedmcdo/pen/PqxKXg
2. https://medium.muz.li/top-30-most-captivating-preloaders-for-your-website-95ed1beff99d
3. https://codepen.io/loilo/pen/EKLJEq
4. https://developers.google.com/web/fundamentals/web-components/shadowdom
5. https://levelup.gitconnected.com/build-your-own-video-chat-with-vue-webrtc-socketio-node-redis-eb51b78f9f55

## Tizen
1. [The Ultimate Guide to Samsung Tizen TV Web Development](https://medium.com/norigintech/the-ultimate-guide-to-samsung-tizen-tv-web-development-f4613f672368)
2. [AppCommon API](https://developer.samsung.com/tv/develop/api-references/samsung-product-api-references/appcommon-api)
3. [Remote Control](https://developer.samsung.com/tv/develop/guides/user-interaction/remote-control)
4. [Keyboard/IME](https://developer.samsung.com/tv/develop/guides/user-interaction/keyboardime)
5. [VoiceControl API](https://developer.samsung.com/tv/develop/api-references/tizen-web-device-api-references/voicecontrol-api)
6. [TVInputDevice API](https://developer.samsung.com/tv/develop/api-references/tizen-web-device-api-references/tvinputdevice-api)
7. [MessagePort API](https://developer.samsung.com/tv/develop/api-references/tizen-web-device-api-references/messageport-api)
8. [Seller Office](https://seller.samsungapps.com/tv/member/logout)

## Authentication
1. [what-the-heck-is-oauth](https://developer.okta.com/blog/2017/06/21/what-the-heck-is-oauth)
2. [okta-auth0](https://ponyfoo.com/articles/okta-auth0-and-the-goblet-of-identity)
3. [OAuth 2.0 Form Post Response Mode](https://openid.net/specs/oauth-v2-form-post-response-mode-1_0.html)
4. [Authorize access to web applications using OpenID Connect and Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-protocols-openid-connect-code)

## SSL
https://medium.freecodecamp.org/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec<br>
https://gist.github.com/fntlnz/cf14feb5a46b2eda428e000157447309<br>
https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/<br>
https://medium.com/beyond-the-helpdesk/lets-encrypt-for-windows-10-e07556c811b4<br>
https://community.letsencrypt.org/t/running-certbot-on-windows-phase-1/28348<br>
https://levelup.gitconnected.com/deploying-ssl-enabled-react-angular-vue-applications-to-aws-using-lets-encrypt-a7aff5a417ee<br>

## Deployment
1. [how-you-can-host-multiple-domain-names-and-projects-in-one-vps](https://medium.com/free-code-camp/how-you-can-host-multiple-domain-names-and-projects-in-one-vps-7aed4f56e7a1)
2. [Deploy Your Secure Vue.js App to AWS with Okta OpenId](https://developer.okta.com/blog/2018/07/03/deploy-vue-app-aws)
3. [Use S3 and CloudFront to host Static Single Page Apps (SPAs) with HTTPs and www-redirects.](https://gist.github.com/bradwestfall/b5b0e450015dbc9b4e56e5f398df48ff)
4. [vue-js-authentication-system-with-node-js-backend passport](https://blog.jscrambler.com/vue-js-authentication-system-with-node-js-backend)

## Advertising
1. [What Is a Demand-Side Platform (DSP) and How Does It Work?](https://clearcode.cc/blog/demand-side-platform/)
2. [What is a Data Management Platform (DMP) and How Does it Work?](https://clearcode.cc/blog/data-management-platforms/)
3. [What is Cookie Syncing and How Does it Work?](https://clearcode.cc/blog/cookie-syncing/)
4. [Leveraging Lambda@Edge for AdTech: Cookie Syncing at the Edge](https://aws.amazon.com/blogs/networking-and-content-delivery/leveraging-lambda-at-edge-for-adtech-cookie-syncing-at-the-edge/)
5. [What is a Data Management Platform (DMP)?](https://www.lotame.com/what-is-a-data-management-platform/)
6. [DMP vs DSP](https://www.lotame.com/dmp-vs-dsp/)
7. [Top 10 Data Management Platforms: An overview	](https://mopinion.com/top-10-data-management-platforms-dmp/)

## ML
https://medium.freecodecamp.org/if-youre-a-developer-transitioning-into-data-science-here-are-your-best-resources-c31928b53cd1<br>

## Bootstrap
1. [bootstrap learning](https://scrimba.com/p/pD5KUE/cdm3asD)
2. [Bootstrap Dashboard SB Admin 2](https://startbootstrap.com/themes/sb-admin-2/)
3. [Bootstrap Dashboard SB Admin 2 Vue](https://github.com/jadsonjs/sb-admin-2-vue)
4. [Bootstrap Dashboard Admindek](https://colorlib.com//polygon/admindek/default/index.html)
5. [Bootstrap Dashboard Adminty](https://colorlib.com//polygon/adminty/default/index.html)

## Internationalization Localization
1. [Setting language with i18n by OS language in Vue router + Vuex](https://itnext.io/setting-language-with-i18n-by-os-language-in-vue-router-vuex-e42c9318c9ec)
2. [Language_demo](https://github.com/malmil/Language_demo)
3. [vue.js: from internationalization (i18n) to localization (l10n) and back again](https://itnext.io/vue-js-from-internationalization-i18n-to-localization-l10n-and-back-again-c715c22adc9b)

## Algo
1. [opengenus](https://discourse.opengenus.org)

## Okta
https://dev-633774-admin.okta.com/
0oa101rp82T2aXjIG357

## codepen.io
https://codepen.io/gcyrillo/pen/KWpQYY<br>
https://codepen.io/jscottsmith/pen/oWyxjp<br>
https://codepen.io/magnus-bergman/pen/pwWPJv<br>
https://codepen.io/LukeBailey/pen/yGYPzK<br>

https://dribbble.com/shots/1880055-Ripple-Sphere/attachments/318673<br>
https://www.kisspng.com/png-lightning-blu-ray-disc-thunder-a-bolt-of-lightning-377677/download-png.html<br>
http://salehriaz.com/Projects/GradientMobileUI/<br>
https://codepen.io/salehriaz/pen/OveeLz<br>
https://giphy.com/gifs/circle-loading-icon-hexagons-cBQBqW7OJblba<br>
https://cdn.dribbble.com/users/563824/screenshots/4155980/untitled-11.gif<br>
https://galiboo.com/static/images/ai-orb-transparent.gif<br>


https://medium.com/@matuzo/writing-css-with-accessibility-in-mind-8514a0007939<br>
https://stackoverflow.com/questions/17982111/sass-variable-in-css-calc-function<br>
https://forum.vuejs.org/t/how-to-completely-reset-the-vuex-store/13611/2<br>
https://vuejsexamples.com/helps-keep-your-vuex-codes-dry/<br>
https://blog.addpipe.com/10-advanced-features-in-html5-video-player/#preloadthevideobeforeplayback<br>
http://dinbror.dk/blog/how-to-preload-entire-html5-video-before-play-solved/<br>

## Bluray
https://www.youtube.com/watch?v=VSBgfsCS-e4<br>
https://www.youtube.com/watch?v=ZR8yUNj47_I<br>

## Ambient
https://github.com/Samsung/Tizen-CSharp-Samples/<br>
https://github.com/SamsungDForum<br>
http://www.gerardpuxhe.com/portfolio/dezeen-samsung-ambient-mode-competition/<br>
https://img.global.news.samsung.com/global/wp-content/uploads/2018/09/ambient-mode-contestants-4.gif<br>
https://img.global.news.samsung.com/global/wp-content/uploads/2018/09/ambient-mode-contestants-1.gif<br>

## Settings
https://www.youtube.com/watch?v=ld_GbmuW0s0<br>
https://www.youtube.com/watch?v=HEmW2WXHS90<br>
https://www.youtube.com/watch?v=IMug_-M0eJ8<br>
https://www.youtube.com/watch?v=1M1FrtfqFFw<br>

## Flux
https://www.digitalcitizen.life/what-screen-resolution-or-aspect-ratio-what-do-720p-1080i-1080p-mean<br>
https://github.com/mavajee/guide__vue-cli-3-multiple-entry-points<br>
https://stackoverflow.com/questions/17982111/sass-variable-in-css-calc-function<br>
https://www.rtings.com/tv/reviews/by-size/size-to-distance-relationship<br>
https://stackoverflow.com/questions/2242086/how-to-detect-the-screen-resolution-with-javascript<br>
https://www.quirksmode.org/blog/archives/2010/04/a_pixel_is_not.html<br>
https://codeitdown.com/hsl-hsb-hsv-color/<br>

https://hackernoon.com/how-to-get-into-product-management-78c58bd9c8cf<br>
https://speakingsherpa.com/how-to-tell-a-business-story-using-the-mckinsey-situation-complication-resolution-scr-framework/<br>
https://medium.com/learning-lab/how-i-learnt-about-cryptocurrencies-and-built-one-in-2-months-5d6d58616358<br>
https://medium.com/learning-lab/how-to-build-your-own-cryptocurrency-proof-of-stake-in-just-a-few-minutes-6d526bca4a91<br>

https://codepen.io/giaco/pen/xNYdLX<br>
https://www.kdnuggets.com/2018/12/activewizards-comparison-speech-processing-apis.html<br>
https://activewizards.com/content/blog/Comparison_of_the_Top_Speech_Processing_APIs/comparison-of-cloud-api-for-speech-table02.png<br>
