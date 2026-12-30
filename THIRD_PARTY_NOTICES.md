# VidPickX 3.0.0 third-party notices / 제3자 고지

The VidPickX Freeware
License applies only to Haksoo Kim's designated proprietary materials.
It does not supersede, condition or restrict upstream licenses. Third-party
rights, including permitted redistribution and sale, remain unchanged.

## Browser-only 3.0.0
The Browser-only release contains 31 extension resources and four
documentation/notice files. No Native host executable, Python, Node.js,
yt-dlp, EJS, FFmpeg, FFprobe, FFplay or runtime archive/wheel is included.
Browser and operating system are independently provided, not redistributed.
Rights in any separately licensed image, code, language resource or other
material remain with the respective rights holders; complete rights
clearance must match the final designated artifacts. No blanket third-party
license-free or patent-free claim is made.

## Full Edition (deferred, not approved)
The following versions identify existing private candidates, not an
authorization to distribute them. Exact artifact license texts,
copyright/attribution and component-level inventory must match the final
delivery, including linked/bundled material.

| Component / candidate | Governing terms / redistribution requirement |
|---|---|
| CPython 3.15.3 Windows embedded | PSF v2, historical and bundled component terms; preserve all applicable notices and provide a change summary if distributing modifications. |
| Node.js 26.15.1 Windows x64 | MIT main code and multiple bundled terms, including npm Artistic-2.0 where delivered. Preserve exact LICENSE and applicable dependency notices. |
| yt-dlp 2026.10.26 | Unlicense for upstream code; preserve applicable bundled third-party licenses/notices from the exact wheel or binary. |
| yt-dlp-ejs 0.8.0 | Unlicense; embedded astring 1.9.0 MIT and meriyah 6.1.4 ISC notices are present in the inspected solver banner. Retain full original copyright, permission and disclaimer texts; check exact output coverage. |
| FFmpeg/FFprobe/FFplay GyanD 9.1 Essentials | Vendor identifies its static builds as GPLv3, with GPL libraries such as libx264/libx265. Exact build and all linked components must be verified before any redistribution. |

### FFmpeg redistribution
FFmpeg upstream is generally LGPL 2.1 or later, but builds incorporating
GPL components are subject to GPL terms. The current GyanD Essentials
candidate is not an LGPL-only build. If Full distributes these binaries,
include the applicable license texts and notices, and provide the exact
machine-readable Corresponding Source under applicable GPL terms, including
build configuration, scripts, patches and covered linked components as
required. For network distribution provide adequate source access with clear
directions alongside the binary; verify availability, completeness and
applicable installation-information obligations. Merely linking to a
generic FFmpeg source page is not evidence of exact corresponding source.
No proprietary Freeware restrictions apply to GPL/LGPL-covered materials.
A separate FFmpeg command-line executable may be an independent work, but
whether the combination is mere aggregation or a covered combined work
depends on the actual integration; this is not a final legal clearance of
the proprietary application. Patent questions are separate.

Official upstream acquisition by the user's installer from a fixed,
verified source is the preferred design for the later Full release;
it reduces VidPickX's direct bundling but does not itself establish license
compatibility, provenance or security. If VidPickX distributes or mirrors
runtime binaries, the applicable redistribution obligations remain.
A verified LGPL-compatible alternative may also be assessed separately,
including any relinking/reverse-engineering rights and linked-library
requirements. Full remains HOLD; no runtime has been approved for public
redistribution by this document.

### Sources
- [Python license](https://docs.python.org/3/license.html)
- [Node.js 26.15.1 license](https://github.com/nodejs/node/blob/v26.15.1/LICENSE)
- [yt-dlp license](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE)
- [yt-dlp third-party licenses](https://github.com/yt-dlp/yt-dlp/blob/master/THIRD_PARTY_LICENSES.txt)
- [EJS project](https://github.com/yt-dlp/ejs)
- [FFmpeg legal guidance](https://ffmpeg.org/legal.html)
- [GyanD builds and license](https://www.gyan.dev/ffmpeg/builds/)
- [GPLv3 text, sections 5–6 and 10](https://gcc.gnu.org/onlinedocs/libstdc%2B%2B/manual/appendix_gpl.html)

국문: VidPickX 자체 Freeware는 외부 오픈소스의 기존 사용·수정·재배포 등
권리를 제한하지 않습니다. Browser-only에는 Native 호스트 및 위 런타임이
포함되지 않습니다. Full은 후속 공개로 보류합니다. Python/Node/yt-dlp/EJS는
정확한 배포 구성에 필요한 저작권·라이선스·고지를 보존해야 합니다.
현재 GyanD FFmpeg Essentials는 공급자 설명상 GPLv3 빌드입니다.
재배포 시 해당 라이선스 전문·고지, 정확한 대응 소스 및 필요한 빌드
설정·스크립트·패치·링크 구성요소를 제공할 의무를 검토·충족해야 합니다.
일반 소스 링크 또는 별도 설치만으로 해당 의무가 충족되었다고 보지 않으며
Freeware 제한을 GPL/LGPL 자료에 적용하지 않습니다. 제품 전체의 결합 형태,
정확한 구성과 배포 의무는 별도 법률 검토 후 확정합니다. Full의 기존 보안
및 FFmpeg HOLD는 유지됩니다.
