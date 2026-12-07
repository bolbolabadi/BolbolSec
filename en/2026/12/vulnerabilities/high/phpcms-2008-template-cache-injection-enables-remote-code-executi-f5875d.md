# phpcms 2008 Template Cache Injection Enables Remote Code Execution

![phpcms 2008 Template Cache Injection Enables Remote Code Execution](http://vulners.com/static/img/kitploit.png)

## Overview

phpcms 2008 contains a dangerous interaction between request handling and template-cache generation. According to the supplied research and exploit repository, a specially crafted `template` value passed to `/type.php` can influence both where a compiled template is written and what PHP code is embedded in that file. The resulting file may be interpreted by the application as a compiled template, allowing an attacker to execute arbitrary PHP code.

The issue is particularly relevant to legacy installations because it targets an old product line and the provided context does not identify an official patch. The two supplied references are closely related: one indexes the exploit repository and the other mirrors the same write-up. They therefore provide useful technical detail but limited independent confirmation.

## How the vulnerable path works

The request handler in `/type.php` accepts the `template` query parameter and forwards it into the template-loading flow:

```php
if(empty($template)) $template = 'type';
...
include template('phpcms', $template);
```

The `template()` helper in `/include/global.func.php` passes the value to `template_compile($module, $template, $istag)` in `/include/template.func.php`. That function constructs a cache filename and generated PHP content using `$template`:

```php
$compiledtplfile = TPL_CACHEPATH.$module.'_'.$template.'.tpl.php';
$content = ($istag || substr($template, 0, 4) == 'tag_')
    ? '<?php function _tag_'.$module.'_'.$template.'($data,$number,$rows,$count,$page,$pages,$setting){ global $PHPCMS,$MODULE,$M,$CATEGORY,$TYPE,$AREA,$GROUP,$MODEL,$templateid,$_userid,$_username;@extract($setting);?>'.template_parse($content,1).'<?php } ?>'
    : template_parse($content);
$strlen = file_put_contents($compiledtplfile, $content);
```

The core weakness is that `$template` is neither restricted to an expected set of template identifiers nor sanitized before it is used in the filesystem path and generated PHP source.

## Exploitation mechanics

The published payload is:

```text
/type.php?template=tag_(){};@unlink(_FILE_);assert($_POST[1]);{//../rss
```

The `tag_` prefix causes the cache compiler to select its tag-template branch. The remaining value is then inserted directly into both the cache path and the generated PHP function declaration. The source material describes path normalization and comment-like syntax as allowing the effective output to land at a predictable location such as `cache_template/rss.tpl.php` or `data/cache_template/rss.tpl.php`.

The planted content includes statements equivalent to:

```php
@unlink(_FILE_);
assert($_POST[1]);
```

If the resulting cache file is later included by an ordinary template-rendering request, attacker-supplied PHP can execute in the context of the web server process. The `assert($_POST[1])` construct supplies a direct execution channel, while the file-deletion statement can remove the cache artifact after execution without undoing other actions performed during the compromise.

### Required preconditions

Exploitation depends on several deployment conditions:

- `/type.php` is reachable by the attacker.
- The web server account can write to the template-cache directory.
- Compiled `.tpl.php` cache files are later executed or included by PHP.

Those conditions are consistent with the normal design of phpcms 2008, where compiled templates are cached and later included. The provided context does not independently verify whether a particular live installation meets them.

## Detection opportunities

Defenders can look for request patterns involving `/type.php` and a `template` parameter that combines a `tag_` prefix with unusual path, PHP, or control characters. Examples of suspicious fragments include:

```text
unlink
assert
$_POST
$_GET
eval
system
base64_decode
```

Filesystem review should also cover `cache_template/*.tpl.php`, particularly newly created or recently modified files. Unexpected PHP syntax, request-derived fragments, or files that differ from the application's known compiled-template set are stronger indicators than timestamps alone. The context does not provide confirmed indicators of compromise from real-world attacks, so these are derived hunting patterns rather than observed threat intelligence.

## Affected scope

The affected product identified by the supplied material is **phpcms 2008**, specifically the combination of `/type.php`, `/include/global.func.php`, and `/include/template.func.php`.

The source does not provide a precise build number, a complete list of affected patch releases, an official advisory, or confirmation about other phpcms versions. It states that phpcms 2008 is an older release that remains in use and that the researchers did not receive a response from the vendor through the official contact channel. Claims about wider product impact or a vendor fix would therefore go beyond the available evidence.

## Risk assessment

The technical mechanism described could have severe consequences because it crosses two boundaries at once: user input reaches filesystem path construction, and user input is embedded into executable PHP. If the affected route is exposed without authentication and the cache directory behaves as designed, the resulting primitive can support unauthenticated code execution, file manipulation, and further compromise.

Nevertheless, the supplied context contains no authoritative vulnerability record, independent exploitation telemetry, confirmed campaign activity, or deployment census. The publication metadata also carries an informational severity assessment because no linked technical record was available for scoring. For a reachable, writable, legacy installation, the practical impact is nevertheless high because the described exploit is public and requires little interaction beyond crafted requests and a subsequent cache inclusion.

The overall severity assigned to this article is **high**: the attack surface is public, the consequence is code execution, and the exploit is documented. Confidence is reduced by the absence of independent validation and precise affected-build information.

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=phpcms-2008-template-cache-injection-enables-remote-code-executi-f5875d)

#phpcms2008 #Remote_Code_Execution #Template_Injection #Legacy_CMS #PHP_Security