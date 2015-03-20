Under consideration
===================

* [List of backlog issues involving backward compatibility removal](https://github.com/ariatemplates/ariatemplates/labels/next-backward-incompatible)

Deprecated features, to be removed in 1.8.1
===========================================

* *(deprecated in 1.6.8 via [GH-1335](https://github.com/ariatemplates/ariatemplates/pull/1335))* A number of skin properties of the Calendar inside `aria.templates.Calendar.[sclass]` were deprecated. Some new properties were added instead. See [this commit](https://github.com/ariatemplates/ariatemplates/commit/ce3a5eee6da41e60ecba8d160e8aee32acd2efa1) for details.
* *(deprecated in 1.7.3 via [GH-1397](https://github.com/ariatemplates/ariatemplates/pull/1397))*. A big refactoring of `aria.core.Browser` and `aria.utils.Device` changed a lot of things in the API. Revert these commits (in the listed order) to remove the backward compatibility layer: [50cddcb4de4ce8df85319091aab7463945090e52](https://github.com/ymeine/ariatemplates/commit/50cddcb4de4ce8df85319091aab7463945090e52) and [925affed591b9702950dc6b90c1ded16790c9525](https://github.com/ymeine/ariatemplates/commit/925affed591b9702950dc6b90c1ded16790c9525). **Note that since this was quite a big change, with additional later modifications and several commits to introduce the compatibility, it is advised to check that all the specific comments delimiting backward compatible code have been removed.**.
* *(deprecated in 1.7.5 via [GH-1428](https://github.com/ariatemplates/ariatemplates/pull/1428))*. The `WidgetRes`'s error messages keys changed. Revert [this commit](https://github.com/ariatemplates/ariatemplates/commit/c2438b7c57805f2b9f95b905ccaefed49ce5b91b) to remove the backward compatibility layer.


Removed in 1.7.1
================

**With 1.7.1 version, we change the versioning for patches: instead of 1.7.1A, 1.7.1B... the patches will go 1.7.1.1, 1.7.1.2... etc.
Also, internal builds that used a dash (1.7-1) will use a dot (1.7.1) instead from now on.**

Other items: ([Removal PR](https://github.com/ariatemplates/ariatemplates/pull/1376/))

* *(deprecated in 1.4.5 via [GH-535](https://github.com/ariatemplates/ariatemplates/pull/535))* `onEmbededElementDispose` in `embed:Element`, use `onEmbeddedElementDispose` instead (typo)

* *(deprecated in 1.4.6 via [GH-551](https://github.com/ariatemplates/ariatemplates/pull/551))* `password` property in `html:TextInput`. Use `attribute.type = password` instead.

* *(deprecated in 1.4.7 via [GH-499](https://github.com/ariatemplates/ariatemplates/pull/499))* compatibility for non-standard dataset keys in `aria.utils.Html`

* *(deprecated in 1.5.2 via [GH-1086](https://github.com/ariatemplates/ariatemplates/pull/1086))* `cssClass` in sections and repeaters. Use `attributes.classList` instead.

* *(deprecated in 1.5.3 via [GH-1099](https://github.com/ariatemplates/ariatemplates/pull/1099))* `escape` modifier. Use `escapeforhtml` modifier instead.

* *(deprecated in 1.5.3 via [GH-1104](https://github.com/ariatemplates/ariatemplates/pull/1104))* unused jsunit classes

* *(deprecated in 1.6.3 via [GH-1124](https://github.com/ariatemplates/ariatemplates/pull/1124))* `onpopstate` event from utils.History. Use `popstate` event instead.

* *(deprecated in 1.6.7 via [GH-1316](https://github.com/ariatemplates/ariatemplates/pull/1316))* boolean param for sync requests in `submitJsonRequest`. Since 1.6.2 the method accepted boolean param (at 4th position) which, when set to `false`, made the request synchronous.

  This was deprecated in 1.6.7 in favor of passing an object with options, which is more versatile and apart from setting `async` flag, can be used to override timeout and headers.
  In other words, if you used
  
      submitJsonRequest(.., .., .., false)
  
  you should use instead:
  
      submitJsonRequest(.., .., .., {async: false})


Removed in 1.6.1
================

* Changes due to introduction of noder-js (see also a [blog article](http://ariatemplates.com/blog/2014/05/noder-js-integration-in-aria-templates/)):
  * `aria.core.ClassMgr` is no longer used for class loading. Its `classComplete` event is no longer raised. Its methods no longer work, except `getBaseLogicalPath` and `unloadClass`.
  * `aria.core.ClassLoader`, `aria.core.CmlClassLoader`, `aria.core.CSSClassLoader`, `aria.core.JSClassLoader`, `aria.core.ResClassLoader`, `aria.core.TmlClassLoader` and `aria.core.TxtClassLoader` are no longer usable.
  * It is no longer possible to create an instance of `aria.core.TplClassLoader`. Its static methods still work, though (they are still used internally by the framework).
  * `aria.core.Cache.content.classes` no longer exists.
  * In case of errors in the class definition, `Aria.classDefinition` raises exceptions instead of only logging errors.
  * `Aria.eval` no longer returns the last evaluated expression. The evaluated code is wrapped in a function such that it will be possible to call `return` with the desired return value. For example:
    
          var one = Aria.eval("1")
    
    has to be replaced, in Aria Templates 1.6.1, by:
    
        var one = Aria.eval("return 1")
  
  * The build process of applications which create a custom packaging of the Aria Templates framework will has to be updated to support version 1.6.1 of Aria Templates

Other changes (see [Removal PR](https://github.com/ariatemplates/ariatemplates/pull/1057/)):

* *(deprecated in 1.5.1 via [GH-1044](https://github.com/ariatemplates/ariatemplates/pull/1044), partially in 1.2.6)* `aria.core.CfgBeans.IOAsyncRequestCfg:postData` in favor of `data`

* *(deprecated in 1.5.1 via [GH-1044](https://github.com/ariatemplates/ariatemplates/pull/1044), partially in 1.3.1)* Usage of `useXHRHeader`, `defaultXHRHeader` in `aria.core.IO`

* *(deprecated in 1.5.1 via [GH-1044](https://github.com/ariatemplates/ariatemplates/pull/1044), partially in 1.3.1)* Usage of `useDefaultPostHeader`, `defaultPostHeader`, `useDefaultContentTypeHeader`,
`defaultContentTypeHeader` in `aria.core.IO` and `postHeader`, `contentTypeHeader` in `aria.core.CfgBeans:IOAsyncRequestCfg`


Removed in 1.5.1
================

* *(deprecated in 1.1.xx)* The default value of `aria.templates.ModuleCtrl._enableMethodEvents` changes to `false`.
It means that method events **`methodCallBegin`, `methodCallEnd`, `methodCallback` won't be raised by default anymore**.
If you rely on them in your code, you should set `this._enableMethodEvents = true` in the constructor of you module controller
**before** calling the parent constructor of `ModuleCtrl`.

* *(deprecated in 1.2.4)* `sprType` in `FrameCfg` in `AriaSkinBeans`

* *(deprecated in 1.3.2 via [GH-254](https://github.com/ariatemplates/ariatemplates/pull/254))* Automatic escaping of HTML backward-compatibility (note it can be reenabled as of 1.6.1 via env settings)

* *(deprecated in 1.4.2 via [GH-441](https://github.com/ariatemplates/ariatemplates/pull/441))* `aria.utils.History` non-standard backward compatibility compliance

* *(deprecated in 1.4.2 via [GH-427](https://github.com/ariatemplates/ariatemplates/pull/427))* `aria.widgets.IconLib` class

* *(deprecated in 1.4.2 via [GH-427](https://github.com/ariatemplates/ariatemplates/pull/427))*  `{bindRefreshTo}` statement. Use `bindRefreshTo` property in the `{section}` statement configuration

* *(deprecated in 1.4.9 via [GH-669](https://github.com/ariatemplates/ariatemplates/pull/669))*  The locales `ko_KO`, `cn_CN`, `tw_TW`, `sp_AR` were deprecated in favor of standards-compliant `ko_KR`, `zh_CN`, `tw_CN`, `ar_SA`

* *(deprecated in 1.4.10 via [GH-711](https://github.com/ariatemplates/ariatemplates/pull/711))* `section`, `Dialog`, `Tooltip`, `Tabpanel` used as containers

* *(deprecated in 1.4.10 via [GH-687](https://github.com/ariatemplates/ariatemplates/pull/687))* `contentMacro` in `@aria:Dialog`

* *(deprecated in 1.4.11 via [GH-713](https://github.com/ariatemplates/ariatemplates/pull/713))* `bindValue` in `@touch:Slider` in favor of `bind.value`

* *(deprecated in 1.4.11 via [GH-733](https://github.com/ariatemplates/ariatemplates/pull/733))* `touch:Dialog` in favor of `touch:Popup`

* *(deprecated in 1.4.12 via [GH-793](https://github.com/ariatemplates/ariatemplates/pull/793))* `TemplateCtxt.getDomId`


Removed in 1.4.1
================

* *(removed in 1.0.x?)* `aria.modules.queuing.SimpleSessionQueuing.pushRequest` - removed obsolete JSDoc

* *(deprecated in 1.0.x)* `display` property in the config of `SubModuleDefinition.` *(Removed from CfgBeans; not found anywhere in the code)*

* *(deprecated in 1.0.x)* The **`setEnvironment`** method in `aria.core.environment.**EnvironmentBase**` and `aria.core.environment.**Customizations**` . Please use `aria.core.AppEnvironment.setEnvironment` instead.

* *(deprecated in 1.0.x)* `getWidgetLib` and `getWidgetLibClassName` methods in `aria.widgets.environment.WidgetSettings`. Consider using  `aria.widgetLibs.environment.WidgetLibsSettings.getWidgetLibs` and `Aria.getClassRef` instead.

* *(deprecated in 1.0.x)* `aria.widgets.environment.**WidgetSettingsCfgBeans.defaultWidgetLib**` (use `aria.widgetLibs.environment.WidgetLibsSettingsCfgBeans.AppCfg.defaultWidgetLibs` instead).

* *(deprecated in 1.0.x)* the methods `aria.widgets.AriaLib.registerWidget` and `.getBeanConfig` were removed

* *(deprecated in 1.0.x)* the `aria.utils.**Event.getElement**` method was removed *(it was marked as protected, so you likely haven't used it)*

* *(deprecated in 1.0.x?)* `_formatCache` in `aria.utils.Number` *(it was marked as private, so you should have not relied on it)*

* *(deprecated in 1.0.x?)* **`onvalidate`** callback in the config of `@aria:TextInput` and `@aria:Select` widgets

* *(deprecated in 1.0.x?)* **objects in interface definition** are no longer represented as `{}`, but either as `{$type: "Object"}` or a shortcut notation `"Object"`

* *(deprecated in 1.1-5)* **`color`** property in the config of **`@aria:Link`** widget

* *(deprecated in 1.1-18)* `DomElementWrapper.getData()` no longer internally checks for expandos prefixed with '_'. Please use 'data-' prefix for expandos. *(Note: most of related code was already removed in 1.3.1 hence you're unlikely to encounter this issue)*

* *(deprecated in 1.1-25)* `aria.resources.DateRes.**firstDayOfWeek**`, please use it through `aria.core.**AppEnvironment**`.

* *(deprecated in 1.1-31)* `aria.widgets.frames.**OldFrame**` - the old type of frames corresponding to sprType 0,1 and 2. Linked to backlog item PB_AT_209.

* *(deprecated in 1.2-4)* numerous skin properties affecting the whole page (in `aria.templates.general`), and also **a global CSS reset**, zeroing padding and margin on body. See http://topspot/index.php/Aria_Templates_release_1.2-4 for details.

* *(deprecated in 1.2-5)* whole `aria.utils.**FormatFactory**` class

Removed in 1.3.1
================

* *(deprecated in 1.0.x)* `aria.core.AppEnvironment`: `customizationsChanged` event

* *(deprecated in 1.0.x)* `aria.core.ResMgr.__getModuleResourceSetClassPath`

* *(deprecated in 1.0.x)* `aria.templates.TemplateCtxt.createId`

* *(deprecated in 1.0.x)* `aria.utils.Number._isValidNumber`

* *(deprecated in 1.1-18)* `aria.templates.DomElementWrapper`: **`getExpando`**, **`setClassName`** and **`getClassName`**

* *(deprecated in 1.1-24)* default vertical alignment of widget is `middle` from now on

* *(deprecated in 1.1-24)* `aria.widgets.calendar.CalendarRes` was moved to `aria.resources.CalendarRes`

* *(deprecated in 1.1-30)* `aria.modules.environment.Environment.getRequestJsonSerializerCfg` was deprecated and replaced by `aria.modules.requestHandler.environment.RequestHandler.getRequestJsonSerializerCfg`
