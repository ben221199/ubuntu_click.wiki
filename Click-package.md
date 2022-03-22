# Click package

The Click package is similar to the Debian package; both are an [Ar archive](https://en.wikipedia.org/wiki/Ar_(Unix)). However, the Click package has file extension `.click` where Debian packages has `.deb`. In this documentation, **[DEB]** means that this is defined by Debian, not by Click.

_Note: When reading a Click package, don't rely on the file extension; this can change in the future. You can recognise a Click file it's content._

## Versions

The Click package format has the following versions:

| Version | Description |
| -- | -- |
| 0.1 | Initial version |
| 0.2 | Adds `hooks` key to manifest format documentation |
| 0.3 | Adds `_click-binary` entry to archive; adds `maintainer` key to manifest |
| 0.4 | Add more keys to manifest |

## File entries

Inside the archive, there are the following entries:

| Name | Value | Version | Required | Description |
| -- | -- | -- | -- | -- |
| `debian-binary` | `2.0\n` | All | ✅ | **[DEB]** This file defines that this archive is a Debian binary and is in version 2.0. Without this file, it is just a normal archive. |
| `_click-binary` | The current Click [version](#versions): `0.4\n` | Since 0.3 | 🟠 (SHOULD) | Debian packages allows files starting with underscores to to be added to the archive. This file defines that the file is a Click package and the format version. However, the file is there since version 0.3, so normally it is not possible to know if it is 0.1 or 0.2 using this way. This file will be immediately placed after `debian-binary`. |
| `control.tar` or `control.tar.gz` | A (GZipped) Tarball | All | ✅ |**[DEB]** The control area of the package. |
| `data.tar` or `data.tar.gz` | A (GZipped) Tarball | All | ✅ | **[DEB]** The data area of the package. |

## Control area

When deflating and decompressing the GZipped Tarball, you will find the following entries:

| Name | Version | Required | Description |
| -- | -- | -- | -- |
| `./` | All | ✅ | **[DEB]** The directory containing the control files. |
| `./control` | All | ✅ | **[DEB]** Information about the package. |
| `./md5sums` | All | ❌ | **[DEB]** MD5 sums of all files in the data area. |
| `./preinst` | All | ❌ | **[DEB]** A maintainer script. In case of Click it can only be used to refuse installing the package using DPKG. |
| `./manifest` | All | ✅ | The manifest of the Click package. |

_Note: The specification didn't mention `conffiles`, `config` and `shlibs`. It also didn't mention `md5sums`, but this file is always/often seen in Click packages. Maintainer scripts (`preinst`, `postinst`, `prerm` and `postrm`) are forbidden. However, `preinst` may only be used to call DPKG directly to refuse installing the package._

### `control`

This file contains information about the package, like maintainer, version, description, etc. These [fields](https://www.debian.org/doc/debian-policy/ch-controlfields.html) are defined by the Debian package format. Also, the Click package format version is defined:

| Name | Value | Version | Required | Description |
| -- | -- | -- | -- | -- |
| `Click-Version` | The current Click [version](#versions): `0.4` | All | ✅ | The Click version. If this field is missing or invalid/unparsable, the installer should refuse installing. |

_Note: All dependency relations (`Depends`, `Pre-Depends`, `Recommends`, `Suggests`, `Breaks`, `Conflicts`, `Provides`, `Replaces`, `Enhances`) are forbidden. Also, programs should not expect values to be in this file; the manifest is leading._

### `md5sums`

This files contains a MD5 checksum for every file in the data area:

```
2bf96065242c099663bac05a7a8be3ff  qml/Main.qml
```

The format is:
 - Hexidecimal representation of the MD5
 - A space (` `)
 - A space (` `) for text mode OR an asterisk (`*`) for binary mode
 - Path to the file relative to the root of the data area
 - Line break (`\n`)

### `preinst`

The content could be something like this:

```shell
#! /bin/sh
echo "Click packages may not be installed directly using dpkg."
echo "Use 'click install' instead."
exit 1
```

### `manifest`

The manifest MUST be in your Click package. It contains JSON and could have the following keys:

| Name | Value | Version | Required | Description |
| -- | -- | -- | -- | -- |
| `name` | `com.example.app` | All | ✅ | The name of the application. Java package name convention is recommended. |
| `version` | `1.2.3` | All | ✅ | The version of the application. |
| `framework` | `ubuntu-sdk-13.10` | All | ✅ | The framework used by the application. Since 0.4, it is possible to add more frameworks, comma seperated. |
| `title` | `My Example App` | All | ❌ | The title of the application. |
| `description` | `This app can do everything.` | All | ❌ | The description of the application. |
| `hooks` | | All | ❌ | The hooks of the application. |
| `maintainer` | `Your FullName <email@domain.org>` | Since 0.3 | ❌ | The maintainer of the application. |
| `installed-size` | `47` | Since 0.4 | ✅ | The installed size of the application. |
| `icon` | | Since 0.4 | ❌ | The icon of the application. If it is not set, [Icon Theme Specification](http://freedesktop.org/wiki/Specifications/icon-theme-spec/) will be used to locate the icon. |
| `architecture` | `all`, `armhf`, etc. | Since 0.4 | ❌ | The architecture of the application. This can be `all` if it supports all architectures. Or a specific architecture, like `armhf`. It can also be an array with multiple architectures. |

Since 0.4, the spec added that keys starting with an underscore (`_`) will be used to define dynamic properties of installed applications. They MUST not appear in the manifest of the package file itself:

| Name | Value | Version | Description |
| -- | -- | -- | -- |
| `_directory` | | Since 0.4 | The absolute path of the directory the app is installed in. |
| `_removable` | `0` or `1` | Since 0.4 | Indicates if the app is removable or not. _Note: In the future, this could maybe changed to a real boolean._ |

_Note: All keys starting with `x-` can be used for local extensions and will not be used by the Click package format._

#### Hooks

In the manifest, the hooks key was always supported, but in 0.1 it was just JSON object with keys and string values and this manifest key wasn't described in the file format documentation. Since 0.2, the the manifest key is decribed, but also has another structure. It is now a JSON object with keys and JSON Object values.

##### 0.1

```json
{
	"hooks":{
		"unity-lens-help": "help/unity-scope-manpages.scope",
		"dbus-service": "services/unity-scope-manpages.service"
	}
}
```

In this case, `unity-lens-help` and `dbus-service` are the hook names and `help/unity-scope-manpages.scope` and `services/unity-scope-manpages.service` are the relative paths to some file in the data area.

##### 0.2 and later

```json
{
	"hooks":{
		"example-app": {
			"apparmor": "apparmor/example-app.json",
			"desktop": "example-app.desktop"
		}
	}
}
```

In this case, `example-app` is the app name. Inside this JSON Object, it is similar as 0.1; `apparmor` and `desktop` are the hook names and `apparmor/example-app.json` and `example-app.desktop` are the relative paths to some file in the data area. Since 0.2, a package can have multiple applications, so it is possible to add more JSON objects (with each object it's own `apparmor` and `desktop` hook).

## Data area

TODO