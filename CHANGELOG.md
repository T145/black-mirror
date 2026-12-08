# Changelog

## [Unreleased](https://github.com/T145/black-mirror/tree/HEAD)

[Full Changelog](https://github.com/T145/black-mirror/compare/latest...HEAD)

**Implemented enhancements:**

- \[feature\]: Whitelist all list provider hosts [\#147](https://github.com/T145/black-mirror/issues/147)
- \[feature\]: sources.adguard seems to be missing? [\#119](https://github.com/T145/black-mirror/issues/119)
- \[FEAT\] Update error handling to not hide messages [\#279](https://github.com/T145/black-mirror/pull/279) ([T145](https://github.com/T145))
- \[FEAT\] Switch container environment to open Chainguard images [\#265](https://github.com/T145/black-mirror/pull/265) ([T145](https://github.com/T145))

**Fixed bugs:**

- \[bug\]: False positive: maniek86.xyz [\#319](https://github.com/T145/black-mirror/issues/319)
- \[bug\]: False Positive: blusyne.lt [\#318](https://github.com/T145/black-mirror/issues/318)
- \[bug\]: Wget refuses to log data [\#195](https://github.com/T145/black-mirror/issues/195)
- \[bug\]: Youtube is blocked [\#191](https://github.com/T145/black-mirror/issues/191)
- \[bug\]: Minor Awk regex bug when processsing schakal [\#190](https://github.com/T145/black-mirror/issues/190)
- \[bug\]: Herrbischoff lists are not downloading during CI [\#129](https://github.com/T145/black-mirror/issues/129)

**Closed issues:**

- \[list\]: False positive – yellowcat.site [\#330](https://github.com/T145/black-mirror/issues/330)
- False positive: wayza.com [\#329](https://github.com/T145/black-mirror/issues/329)
- \[list\]: Remove false positive turisti.al [\#328](https://github.com/T145/black-mirror/issues/328)
- \[docs\]: Outdated/Dead links. [\#263](https://github.com/T145/black-mirror/issues/263)
- \[list\]:  Add lists from Hydra Dragon Antivirus [\#216](https://github.com/T145/black-mirror/issues/216)
- Track down Windscribe's Social & Cryptominers lists [\#27](https://github.com/T145/black-mirror/issues/27)
- \[feature\]: Create a JSON schema file for sources.json [\#24](https://github.com/T145/black-mirror/issues/24)

**Merged pull requests:**

- fix\(actions\): Point Snyk container scan at the real Dockerfile [\#337](https://github.com/T145/black-mirror/pull/337) ([T145](https://github.com/T145))
- chore: finalize develop into master \(Wolfi perl TLS stack + whitelist additions\) [\#332](https://github.com/T145/black-mirror/pull/332) ([T145](https://github.com/T145))
- chore: finalize develop into master \(resolve PRs \#320-\#327\) [\#331](https://github.com/T145/black-mirror/pull/331) ([T145](https://github.com/T145))
- \[list\]: Add OffSeq Mirage honeypot IPv4 list [\#327](https://github.com/T145/black-mirror/pull/327) ([thistehneisen](https://github.com/thistehneisen))
- Replace the dead zonefiles.io feeds with their NetAPI equivalents [\#326](https://github.com/T145/black-mirror/pull/326) ([slavaolesik](https://github.com/slavaolesik))
- chore\(deps\): bump the npm\_and\_yarn group across 1 directory with 9 updates [\#325](https://github.com/T145/black-mirror/pull/325) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 3.0.0 to 3.0.2 in /.github/workflows [\#324](https://github.com/T145/black-mirror/pull/324) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 4.0.0 to 4.2.0 in /.github/workflows [\#323](https://github.com/T145/black-mirror/pull/323) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 6 to 7 in /.github/workflows [\#322](https://github.com/T145/black-mirror/pull/322) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 4.1.0 to 4.6.0 in /.github/workflows [\#321](https://github.com/T145/black-mirror/pull/321) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 7.1.0 to 7.3.0 in /.github/workflows [\#320](https://github.com/T145/black-mirror/pull/320) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from f53a62c26ed5971dd2ed8768e4142f08c767ea37 to 32e98448120552541e630c7992836985b7c00748 in /.github/workflows [\#317](https://github.com/T145/black-mirror/pull/317) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump Firenza/secrets-to-env from 1.3.0 to 1.4.0 in /.github/workflows [\#316](https://github.com/T145/black-mirror/pull/316) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.19.2 to 7.1.0 in /.github/workflows [\#315](https://github.com/T145/black-mirror/pull/315) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 8.0.0 to 8.0.1 in /.github/workflows [\#314](https://github.com/T145/black-mirror/pull/314) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.12.0 to 4.0.0 in /.github/workflows [\#313](https://github.com/T145/black-mirror/pull/313) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump uuid from 13.0.0 to 13.0.2 in the npm\_and\_yarn group across 1 directory [\#312](https://github.com/T145/black-mirror/pull/312) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from fc84150d7c7500bbbaedb7ec522588fcc41f4d4d to f53a62c26ed5971dd2ed8768e4142f08c767ea37 in /.github/workflows [\#311](https://github.com/T145/black-mirror/pull/311) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump GeekyEggo/delete-artifact from e46cfb9575865f907c2beb2e4170b5f4c7d77c52 to d79b2442431e4adbc383d29a28e630374eceb303 in /.github/workflows [\#310](https://github.com/T145/black-mirror/pull/310) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 4.0.0 to 4.1.0 in /.github/workflows [\#309](https://github.com/T145/black-mirror/pull/309) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 7.0.0 to 7.0.1 in /.github/workflows [\#308](https://github.com/T145/black-mirror/pull/308) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.5.0 to 3.0.0 in /.github/workflows [\#307](https://github.com/T145/black-mirror/pull/307) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump the npm\_and\_yarn group across 1 directory with 5 updates [\#306](https://github.com/T145/black-mirror/pull/306) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 3.7.0 to 4.0.0 in /.github/workflows [\#305](https://github.com/T145/black-mirror/pull/305) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 3.7.0 to 4.0.0 in /.github/workflows [\#304](https://github.com/T145/black-mirror/pull/304) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 7.0.0 to 8.0.0 in /.github/workflows [\#303](https://github.com/T145/black-mirror/pull/303) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 6.0.0 to 7.0.0 in /.github/workflows [\#302](https://github.com/T145/black-mirror/pull/302) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump the npm\_and\_yarn group across 1 directory with 5 updates [\#301](https://github.com/T145/black-mirror/pull/301) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.18.0 to 6.19.2 in /.github/workflows [\#300](https://github.com/T145/black-mirror/pull/300) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix\(list\): Attempt whitelisting using a wrapper ftn [\#298](https://github.com/T145/black-mirror/pull/298) ([T145](https://github.com/T145))
- fix\(v2\): Patch whitelist application again [\#297](https://github.com/T145/black-mirror/pull/297) ([T145](https://github.com/T145))
- \[FIX\] Disable Dependabot NPM checks; fix whitelist application [\#296](https://github.com/T145/black-mirror/pull/296) ([T145](https://github.com/T145))
- \[FIX\] Update actions & fix whitelisting [\#294](https://github.com/T145/black-mirror/pull/294) ([T145](https://github.com/T145))
- \[FIX\] Resolve Parsort not finding Perl [\#293](https://github.com/T145/black-mirror/pull/293) ([T145](https://github.com/T145))
- chore\(deps\): bump docker/login-action from 3.3.0 to 3.7.0 in /.github/workflows [\#292](https://github.com/T145/black-mirror/pull/292) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.8.0 to 3.12.0 in /.github/workflows [\#291](https://github.com/T145/black-mirror/pull/291) ([dependabot[bot]](https://github.com/apps/dependabot))
- \[FIX\] More workflow tweaks [\#288](https://github.com/T145/black-mirror/pull/288) ([T145](https://github.com/T145))
- chore\(deps\): bump github/codeql-action from 3 to 4 in /.github/workflows [\#286](https://github.com/T145/black-mirror/pull/286) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.2.0 to 2.5.0 in /.github/workflows [\#285](https://github.com/T145/black-mirror/pull/285) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/setup-node from 6.1.0 to 6.2.0 in /.github/workflows [\#284](https://github.com/T145/black-mirror/pull/284) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 3.2.0 to 3.7.0 in /.github/workflows [\#283](https://github.com/T145/black-mirror/pull/283) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from 0b492c0d951b87f3cd12523a542dbd156c1dbc80 to fc84150d7c7500bbbaedb7ec522588fcc41f4d4d in /.github/workflows [\#282](https://github.com/T145/black-mirror/pull/282) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix\(v2\): Patch dos2unix conversion and domain greping [\#281](https://github.com/T145/black-mirror/pull/281) ([T145](https://github.com/T145))
- fix\(scripts\): Add back Perl shebangs [\#280](https://github.com/T145/black-mirror/pull/280) ([T145](https://github.com/T145))
- \[FIX\]: Resolve Adguard Hostlist Compiler errors [\#278](https://github.com/T145/black-mirror/pull/278) ([T145](https://github.com/T145))
- chore\(deps\): bump actions/checkout from 4 to 6 in /.github/workflows [\#277](https://github.com/T145/black-mirror/pull/277) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 4.1.8 to 7.0.0 in /.github/workflows [\#276](https://github.com/T145/black-mirror/pull/276) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.10.0 to 6.18.0 in /.github/workflows [\#275](https://github.com/T145/black-mirror/pull/275) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4.5.0 to 6.0.0 in /.github/workflows [\#274](https://github.com/T145/black-mirror/pull/274) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump pnpm/action-setup from 9fd676a19091d4595eefd76e4bd31c97133911f1 to 41ff72655975bd51cab0327fa583b6e92b6d3061 in /.github/workflows [\#273](https://github.com/T145/black-mirror/pull/273) ([dependabot[bot]](https://github.com/apps/dependabot))
- \[FIX\]: Reconfigure OpenSSL on the Docker image [\#272](https://github.com/T145/black-mirror/pull/272) ([T145](https://github.com/T145))
- \[FIX\] Resolve Docker image build errors [\#271](https://github.com/T145/black-mirror/pull/271) ([T145](https://github.com/T145))
- \[FIX\] Resolve Docker build errors [\#270](https://github.com/T145/black-mirror/pull/270) ([T145](https://github.com/T145))
- \[FIX\] Resolve reported Actions errors [\#269](https://github.com/T145/black-mirror/pull/269) ([T145](https://github.com/T145))
- chore\(deps\): bump tar from 7.5.2 to 7.5.3 in the npm\_and\_yarn group across 1 directory [\#268](https://github.com/T145/black-mirror/pull/268) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump diff from 8.0.2 to 8.0.3 in the npm\_and\_yarn group across 1 directory [\#267](https://github.com/T145/black-mirror/pull/267) ([dependabot[bot]](https://github.com/apps/dependabot))
- \[FIX\] Get MegaLinter running again [\#266](https://github.com/T145/black-mirror/pull/266) ([T145](https://github.com/T145))
- chore\(deps\): bump brace-expansion from 1.1.11 to 1.1.12 in the npm\_and\_yarn group across 1 directory [\#261](https://github.com/T145/black-mirror/pull/261) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4.4.3 to 4.5.0 in /.github/workflows [\#260](https://github.com/T145/black-mirror/pull/260) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.7.1 to 3.8.0 in /.github/workflows [\#259](https://github.com/T145/black-mirror/pull/259) ([dependabot[bot]](https://github.com/apps/dependabot))
- Update reference to Phishing.Database. [\#258](https://github.com/T145/black-mirror/pull/258) ([phishing-database-bot](https://github.com/phishing-database-bot))
- chore\(deps\): bump softprops/action-gh-release from 2.1.0 to 2.2.0 in /.github/workflows [\#257](https://github.com/T145/black-mirror/pull/257) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from 050015d40644de3e8d2365687c1fbc235352bcff to 0b492c0d951b87f3cd12523a542dbd156c1dbc80 in /.github/workflows [\#256](https://github.com/T145/black-mirror/pull/256) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.9.0 to 6.10.0 in /.github/workflows [\#255](https://github.com/T145/black-mirror/pull/255) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump cross-spawn from 7.0.3 to 7.0.6 in the npm\_and\_yarn group across 1 directory [\#254](https://github.com/T145/black-mirror/pull/254) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.9 to 2.1.0 in /.github/workflows [\#253](https://github.com/T145/black-mirror/pull/253) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.8 to 2.0.9 in /.github/workflows [\#252](https://github.com/T145/black-mirror/pull/252) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4.4.0 to 4.4.3 in /.github/workflows [\#251](https://github.com/T145/black-mirror/pull/251) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from ac8823709a85c7ce090849ac3e5fe24d006f6e18 to 050015d40644de3e8d2365687c1fbc235352bcff in /.github/workflows [\#248](https://github.com/T145/black-mirror/pull/248) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.6.1 to 3.7.1 in /.github/workflows [\#247](https://github.com/T145/black-mirror/pull/247) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.7.0 to 6.9.0 in /.github/workflows [\#244](https://github.com/T145/black-mirror/pull/244) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump snyk/actions from 14818c4695ecc4045f33c9cee9e795a788711ca4 to cdb760004ba9ea4d525f2e043745dfe85bb9077e in /.github/workflows [\#241](https://github.com/T145/black-mirror/pull/241) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump GeekyEggo/delete-artifact from 25f053dcb5725e0740d61080a3698f7820b6a050 to e46cfb9575865f907c2beb2e4170b5f4c7d77c52 in /.github/workflows [\#240](https://github.com/T145/black-mirror/pull/240) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump GeekyEggo/delete-artifact from 7ef9ad14db68b2b805c8b43c32cd3f79d501804c to 25f053dcb5725e0740d61080a3698f7820b6a050 in /.github/workflows [\#239](https://github.com/T145/black-mirror/pull/239) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4.3.6 to 4.4.0 in /.github/workflows [\#238](https://github.com/T145/black-mirror/pull/238) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.6.1 to 6.7.0 in /.github/workflows [\#237](https://github.com/T145/black-mirror/pull/237) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.5.0 to 6.6.1 in /.github/workflows [\#236](https://github.com/T145/black-mirror/pull/236) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4.3.4 to 4.3.6 in /.github/workflows [\#234](https://github.com/T145/black-mirror/pull/234) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.6.0 to 3.6.1 in /.github/workflows [\#232](https://github.com/T145/black-mirror/pull/232) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.5.0 to 3.6.0 in /.github/workflows [\#231](https://github.com/T145/black-mirror/pull/231) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.4.1 to 6.5.0 in /.github/workflows [\#230](https://github.com/T145/black-mirror/pull/230) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 3.2.0 to 3.3.0 in /.github/workflows [\#229](https://github.com/T145/black-mirror/pull/229) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 3.1.0 to 3.2.0 in /.github/workflows [\#228](https://github.com/T145/black-mirror/pull/228) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.4.0 to 3.5.0 in /.github/workflows [\#227](https://github.com/T145/black-mirror/pull/227) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.7 to 2.0.8 in /.github/workflows [\#226](https://github.com/T145/black-mirror/pull/226) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.6 to 2.0.7 in /.github/workflows [\#225](https://github.com/T145/black-mirror/pull/225) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.4.0 to 6.4.1 in /.github/workflows [\#224](https://github.com/T145/black-mirror/pull/224) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.3.0 to 6.4.0 in /.github/workflows [\#222](https://github.com/T145/black-mirror/pull/222) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 79616d2ded92999fceefea2ca2e4bdf6101fa919 to 0b2256b8c012f0828dc542b3febcab082c67f72b in /.github/workflows [\#221](https://github.com/T145/black-mirror/pull/221) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 4.1.7 to 4.1.8 in /.github/workflows [\#220](https://github.com/T145/black-mirror/pull/220) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.3.0 to 3.4.0 in /.github/workflows [\#219](https://github.com/T145/black-mirror/pull/219) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from b12b38b5fe75585e04f6aa3fd11fea2f4385ab7f to 5927c834f5b4fdf503fca6f4c7eccda82949e1ee in /.github/workflows [\#218](https://github.com/T145/black-mirror/pull/218) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.2.0 to 6.3.0 in /.github/workflows [\#217](https://github.com/T145/black-mirror/pull/217) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 6.1.0 to 6.2.0 in /.github/workflows [\#215](https://github.com/T145/black-mirror/pull/215) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 5.4.0 to 6.1.0 in /.github/workflows [\#214](https://github.com/T145/black-mirror/pull/214) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.5 to 2.0.6 in /.github/workflows [\#213](https://github.com/T145/black-mirror/pull/213) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4.1.6 to 4.1.7 in /.github/workflows [\#210](https://github.com/T145/black-mirror/pull/210) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 5.3.0 to 5.4.0 in /.github/workflows [\#209](https://github.com/T145/black-mirror/pull/209) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 3.1.0 to 3.2.0 in /.github/workflows [\#207](https://github.com/T145/black-mirror/pull/207) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4.1.5 to 4.1.6 in /.github/workflows [\#206](https://github.com/T145/black-mirror/pull/206) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from a318853e1ca0aed974d9a86aa6c4e88629b35508 to b12b38b5fe75585e04f6aa3fd11fea2f4385ab7f in /.github/workflows [\#205](https://github.com/T145/black-mirror/pull/205) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.4 to 2.0.5 in /.github/workflows [\#204](https://github.com/T145/black-mirror/pull/204) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from b7249025a94417def5eea224a7408d279c7becfb to a318853e1ca0aed974d9a86aa6c4e88629b35508 in /.github/workflows [\#203](https://github.com/T145/black-mirror/pull/203) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4.1.4 to 4.1.5 in /.github/workflows [\#202](https://github.com/T145/black-mirror/pull/202) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from 4b8a201e31cadd9829df349894b28c54e6c19fe6 to 7d0ca8f849305c56d36f992cfb1519b1af5b33f8 in /.github/workflows [\#196](https://github.com/T145/black-mirror/pull/196) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4.1.3 to 4.1.4 in /.github/workflows [\#193](https://github.com/T145/black-mirror/pull/193) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 4.1.6 to 4.1.7 in /.github/workflows [\#192](https://github.com/T145/black-mirror/pull/192) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from c45cd9913c6df54e0500cd666ee82ade9385ece6 to f5cb87b1a419dc6380d9b72c81134e005cbdc1f6 in /.github/workflows [\#188](https://github.com/T145/black-mirror/pull/188) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 4.1.5 to 4.1.6 in /.github/workflows [\#187](https://github.com/T145/black-mirror/pull/187) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from b06cde36fc32a3ee94080e87258567f73f921537 to 79616d2ded92999fceefea2ca2e4bdf6101fa919 in /.github/workflows [\#186](https://github.com/T145/black-mirror/pull/186) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4.1.2 to 4.1.3 in /.github/workflows [\#185](https://github.com/T145/black-mirror/pull/185) ([dependabot[bot]](https://github.com/apps/dependabot))
- Add Jarelllama's Scam Blocklist to v2/manifest.json \#179 [\#183](https://github.com/T145/black-mirror/pull/183) ([jarelllama](https://github.com/jarelllama))
- chore\(deps\): bump actions/download-artifact from 4.1.4 to 4.1.5 in /.github/workflows [\#182](https://github.com/T145/black-mirror/pull/182) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 18bf333cd2249fbbbdb605fd9d9ed57efd7adf34 to b06cde36fc32a3ee94080e87258567f73f921537 in /.github/workflows [\#181](https://github.com/T145/black-mirror/pull/181) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from ef09cdac3e2d3e60d8ccadda691f4f1cec5035cb to 18bf333cd2249fbbbdb605fd9d9ed57efd7adf34 in /.github/workflows [\#180](https://github.com/T145/black-mirror/pull/180) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 04a8d28c228b3f4b8a1aeac1242de40d0c1e5493 to b7249025a94417def5eea224a7408d279c7becfb in /.github/workflows [\#177](https://github.com/T145/black-mirror/pull/177) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from e040c596f0a65570b339c60818081175bcf82d11 to 4b8a201e31cadd9829df349894b28c54e6c19fe6 in /.github/workflows [\#174](https://github.com/T145/black-mirror/pull/174) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 13c418a7a83fd3d2be64d58f68c94a6f1951d3ce to 04a8d28c228b3f4b8a1aeac1242de40d0c1e5493 in /.github/workflows [\#172](https://github.com/T145/black-mirror/pull/172) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.2.0 to 3.3.0 in /.github/workflows [\#170](https://github.com/T145/black-mirror/pull/170) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from 37e350393ce2a682752c668d766430b127a0e45e to c45cd9913c6df54e0500cd666ee82ade9385ece6 in /.github/workflows [\#169](https://github.com/T145/black-mirror/pull/169) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from 79640f18bb90f084451caabf9e807a4e3ef28b02 to 37e350393ce2a682752c668d766430b127a0e45e in /.github/workflows [\#167](https://github.com/T145/black-mirror/pull/167) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump otto-de/purge-deprecated-workflow-runs from 92c76f4e319728cef930489ae0ac7dd5e72e550e to 9153ae001447f83141bc1fd902bad64ea2ce42c5 in /.github/workflows [\#166](https://github.com/T145/black-mirror/pull/166) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump GeekyEggo/delete-artifact from 3f83cd6bfd1bb806746002ab8b59cc6f76f1740f to 7ef9ad14db68b2b805c8b43c32cd3f79d501804c in /.github/workflows [\#163](https://github.com/T145/black-mirror/pull/163) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 5.2.0 to 5.3.0 in /.github/workflows [\#162](https://github.com/T145/black-mirror/pull/162) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 3.1.0 to 3.2.0 in /.github/workflows [\#161](https://github.com/T145/black-mirror/pull/161) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 5139682d94efc37792e6b54386b5b470a68a4737 to e92390c5fb421da1463c202d546fed0ec5c39f20 in /.github/workflows [\#160](https://github.com/T145/black-mirror/pull/160) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 2.0.2 to 2.0.4 in /.github/workflows [\#159](https://github.com/T145/black-mirror/pull/159) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4.1.1 to 4.1.2 in /.github/workflows [\#158](https://github.com/T145/black-mirror/pull/158) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from cd6cc6efdc274185f186d2a0ca6856403b230d0d to 79640f18bb90f084451caabf9e807a4e3ef28b02 in /.github/workflows [\#156](https://github.com/T145/black-mirror/pull/156) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from 4634c16e79c963813287e889244c50009e7f0981 to d99959edae48b5ffffd7b00da66dcdb0a33a52ee in /.github/workflows [\#155](https://github.com/T145/black-mirror/pull/155) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 831ca179d3cf91cf0c90ca465a408fa61e2129a2 to af5a7ed5ba88268d5278f7203fb52cd833f66d6e in /.github/workflows [\#154](https://github.com/T145/black-mirror/pull/154) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from 1a433c6dd89ce95368c1d416c0e47afa10bc2b8c to cd6cc6efdc274185f186d2a0ca6856403b230d0d in /.github/workflows [\#151](https://github.com/T145/black-mirror/pull/151) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 348754975ef0295bfa2c111cba996120cfdf8a5d to c850b930e6ba138125429b7e5c93fc707a7f8427 in /.github/workflows [\#150](https://github.com/T145/black-mirror/pull/150) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from b3eddbb94c4146a0988a620b01720afe50639271 to 831ca179d3cf91cf0c90ca465a408fa61e2129a2 in /.github/workflows [\#149](https://github.com/T145/black-mirror/pull/149) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from edfb0fe6204400c56fbfd3feba3fe9ad1adfa345 to 0d103c3126aa41d772a8362f6aa67afac040f80c in /.github/workflows [\#141](https://github.com/T145/black-mirror/pull/141) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from e0e4588fad221d38ee467c0bffd91115366dc0c5 to 13c418a7a83fd3d2be64d58f68c94a6f1951d3ce in /.github/workflows [\#140](https://github.com/T145/black-mirror/pull/140) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 4976231911ebf5f32aad765192d35f942aa48cb8 to b3eddbb94c4146a0988a620b01720afe50639271 in /.github/workflows [\#138](https://github.com/T145/black-mirror/pull/138) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 83a00bc1ab5ded6580f31df1c49e6aaa932d840d to 5139682d94efc37792e6b54386b5b470a68a4737 in /.github/workflows [\#137](https://github.com/T145/black-mirror/pull/137) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from 4d160c5e4d67c62e67f03ae49aa38359e964139a to e040c596f0a65570b339c60818081175bcf82d11 in /.github/workflows [\#136](https://github.com/T145/black-mirror/pull/136) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump Mattraks/delete-workflow-runs from 99626ea7e2020a8ab987073a1e127e2597102694 to c3872d103f18a947d291cd2c3c81c90397b4b830 in /.github/workflows [\#135](https://github.com/T145/black-mirror/pull/135) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from 224c1e160604b84c3c9e54cc9848a5c34870edc3 to 1a433c6dd89ce95368c1d416c0e47afa10bc2b8c in /.github/workflows [\#134](https://github.com/T145/black-mirror/pull/134) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 5306bad0baa6b616b9934712d4eba8da2112606d to e0e4588fad221d38ee467c0bffd91115366dc0c5 in /.github/workflows [\#133](https://github.com/T145/black-mirror/pull/133) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4c0ff1c489dca52fedb26375d7d8fe7bd9233f19 to ef09cdac3e2d3e60d8ccadda691f4f1cec5035cb in /.github/workflows [\#132](https://github.com/T145/black-mirror/pull/132) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 3d58c274f17dffee475a5520cbe67f0a882c4dbb to 83a00bc1ab5ded6580f31df1c49e6aaa932d840d in /.github/workflows [\#130](https://github.com/T145/black-mirror/pull/130) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from 7ab65a1a0aa50760bcbaec364d55956e4bcec163 to 224c1e160604b84c3c9e54cc9848a5c34870edc3 in /.github/workflows [\#128](https://github.com/T145/black-mirror/pull/128) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 3a8048248f2f288c271830f8ecf2a1c5d8eb0e9a to 4c0ff1c489dca52fedb26375d7d8fe7bd9233f19 in /.github/workflows [\#126](https://github.com/T145/black-mirror/pull/126) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump softprops/action-gh-release from c9b46fe7aad9f02afd89b12450b780f52dacfb2d to 4634c16e79c963813287e889244c50009e7f0981 in /.github/workflows [\#125](https://github.com/T145/black-mirror/pull/125) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 3ad8411bbdac537922aa8fb779989d55b1df4a4e to 348754975ef0295bfa2c111cba996120cfdf8a5d in /.github/workflows [\#124](https://github.com/T145/black-mirror/pull/124) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from 12f68633e45c72459cd040c868605f2471c7f63b to 4d160c5e4d67c62e67f03ae49aa38359e964139a in /.github/workflows [\#123](https://github.com/T145/black-mirror/pull/123) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump tj-actions/github-changelog-generator from 120e016b1f3307c74233ed979c18a1a83a1b7ccd to 7ab65a1a0aa50760bcbaec364d55956e4bcec163 in /.github/workflows [\#122](https://github.com/T145/black-mirror/pull/122) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 2b28f2a8545204e21203248d81ca7dd077f9a74d to 4976231911ebf5f32aad765192d35f942aa48cb8 in /.github/workflows [\#121](https://github.com/T145/black-mirror/pull/121) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump geekyeggo/delete-artifact from 2 to 4 in /.github/workflows [\#118](https://github.com/T145/black-mirror/pull/118) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 3 to 4 in /.github/workflows [\#117](https://github.com/T145/black-mirror/pull/117) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/download-artifact from 3 to 4 in /.github/workflows [\#116](https://github.com/T145/black-mirror/pull/116) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump stefanzweifel/git-auto-commit-action from 4 to 5 in /.github/workflows [\#114](https://github.com/T145/black-mirror/pull/114) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-buildx-action from 2 to 3 in /.github/workflows [\#113](https://github.com/T145/black-mirror/pull/113) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/setup-qemu-action from 2 to 3 in /.github/workflows [\#112](https://github.com/T145/black-mirror/pull/112) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 4 to 5 in /.github/workflows [\#111](https://github.com/T145/black-mirror/pull/111) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump otto-de/purge-deprecated-workflow-runs from 1 to 2 in /.github/workflows [\#110](https://github.com/T145/black-mirror/pull/110) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/login-action from 2 to 3 in /.github/workflows [\#109](https://github.com/T145/black-mirror/pull/109) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 3 to 4 in /.github/workflows [\#108](https://github.com/T145/black-mirror/pull/108) ([dependabot[bot]](https://github.com/apps/dependabot))
- \[Snyk\] Upgrade mega-linter-runner from 6.22.2 to 7.0.0 [\#107](https://github.com/T145/black-mirror/pull/107) ([T145](https://github.com/T145))
- chore\(deps\): bump tj-actions/github-changelog-generator from 1.18 to 1.19 in /.github/workflows [\#106](https://github.com/T145/black-mirror/pull/106) ([dependabot[bot]](https://github.com/apps/dependabot))

## [latest](https://github.com/T145/black-mirror/tree/latest) (2023-05-11)

[Full Changelog](https://github.com/T145/black-mirror/compare/4.0.0...latest)

**Implemented enhancements:**

- \[feature\]: Improve CIDR processing [\#105](https://github.com/T145/black-mirror/issues/105)
- \[feature\]: Convert ATS to a Lychee GitHub task [\#102](https://github.com/T145/black-mirror/issues/102)
- \[feature\]: Categorize the domain list into unique topics for V2 [\#96](https://github.com/T145/black-mirror/issues/96)

**Fixed bugs:**

- \[bug\]: Windscribe downloads are being blocked [\#87](https://github.com/T145/black-mirror/issues/87)

**Merged pull requests:**

- V2 [\#104](https://github.com/T145/black-mirror/pull/104) ([T145](https://github.com/T145))
- chore\(deps\): bump peter-evans/create-pull-request from 4 to 5 in /.github/workflows [\#103](https://github.com/T145/black-mirror/pull/103) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 2 to 3 [\#101](https://github.com/T145/black-mirror/pull/101) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump docker/build-push-action from 3 to 4 [\#100](https://github.com/T145/black-mirror/pull/100) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump KevinRohn/github-full-release-data from 2.0.2 to 2.0.4 [\#99](https://github.com/T145/black-mirror/pull/99) ([dependabot[bot]](https://github.com/apps/dependabot))
- Update stalkerware repository URL [\#98](https://github.com/T145/black-mirror/pull/98) ([Te-k](https://github.com/Te-k))
- \[Snyk\] Security upgrade ubuntu from impish to latest [\#97](https://github.com/T145/black-mirror/pull/97) ([snyk-bot](https://github.com/snyk-bot))

## [4.0.0](https://github.com/T145/black-mirror/tree/4.0.0) (2022-05-10)

[Full Changelog](https://github.com/T145/black-mirror/compare/v4.0.0...4.0.0)

**Implemented enhancements:**

- \[feature\]: Block Blogspot & Tubmlr TLDs and ignore all subdomains to debloat the list. [\#77](https://github.com/T145/black-mirror/issues/77)
- Regularly scan every source to determine if any are fully redundant, and create an issue reporting the analytics [\#20](https://github.com/T145/black-mirror/issues/20)

## [v4.0.0](https://github.com/T145/black-mirror/tree/v4.0.0) (2022-05-09)

[Full Changelog](https://github.com/T145/black-mirror/compare/latest-domain...v4.0.0)

**Implemented enhancements:**

- \[feature\]: Filter bogons and reserved CIDR blocks [\#68](https://github.com/T145/black-mirror/issues/68)
- Use more strict line match cases [\#67](https://github.com/T145/black-mirror/issues/67)
- Add alternate file mirrors [\#66](https://github.com/T145/black-mirror/issues/66)
- Use dnsx to find live IPs from a CIDR range [\#56](https://github.com/T145/black-mirror/issues/56)
- Use dnsx to determine if associated hostnames have addresses [\#6](https://github.com/T145/black-mirror/issues/6)

**Fixed bugs:**

- \[bug\]: GitHub messed up CI, so we'll just wait on a fix for now [\#85](https://github.com/T145/black-mirror/issues/85)
- \[bug\]: Fix Abuse.ch FeodoTracker and SSLBL IP lists [\#72](https://github.com/T145/black-mirror/issues/72)
- \[bug\]: Domains beginning with "-" and containing comments appear in the domain list [\#71](https://github.com/T145/black-mirror/issues/71)
- \[bug\]: Unexpected content in black\_domain [\#70](https://github.com/T145/black-mirror/issues/70)
- \[bug\]: Garbage in the IPv4 CIDR list [\#69](https://github.com/T145/black-mirror/issues/69)
- \[bug\] Some release artifacts have hashes in their filename [\#65](https://github.com/T145/black-mirror/issues/65)
- \[bug\] IPv6 addresses are being detected when processing IPv4 addresses. [\#64](https://github.com/T145/black-mirror/issues/64)
- \[bug\] Garbage text appearing in the domain list [\#63](https://github.com/T145/black-mirror/issues/63)

**Closed issues:**

- Use twint to scrape some feeds [\#54](https://github.com/T145/black-mirror/issues/54)
- Add unique sources and maybe some mirrors from MISP's feeds [\#45](https://github.com/T145/black-mirror/issues/45)
- Find some white and black sources in MISP's warninglists [\#44](https://github.com/T145/black-mirror/issues/44)
- Add unique and found blocklist-tools sources [\#40](https://github.com/T145/black-mirror/issues/40)

## [latest-domain](https://github.com/T145/black-mirror/tree/latest-domain) (2021-09-28)

[Full Changelog](https://github.com/T145/black-mirror/compare/latest-ipv4...latest-domain)

## [latest-ipv4](https://github.com/T145/black-mirror/tree/latest-ipv4) (2021-09-28)

[Full Changelog](https://github.com/T145/black-mirror/compare/latest-ipv6...latest-ipv4)

## [latest-ipv6](https://github.com/T145/black-mirror/tree/latest-ipv6) (2021-09-28)

[Full Changelog](https://github.com/T145/black-mirror/compare/auto-build-20210607...latest-ipv6)

**Implemented enhancements:**

- Create separate GitHub releases for each build format [\#55](https://github.com/T145/black-mirror/issues/55)
- Create separate domain builds according to TLD [\#53](https://github.com/T145/black-mirror/issues/53)
- If a build fails, don't upload the release [\#52](https://github.com/T145/black-mirror/issues/52)
- Create a separate IPv4 CIDR blocks release [\#51](https://github.com/T145/black-mirror/issues/51)
- List Pihole-compatible sources in a single-line text file [\#43](https://github.com/T145/black-mirror/issues/43)
- Use column and mawk to process CSV files [\#41](https://github.com/T145/black-mirror/issues/41)
- Expand IPv4 CIDR blocks and IPv6 addresses so they can be handled properly [\#39](https://github.com/T145/black-mirror/issues/39)
- Shrink the IPv4 build by grouping similar IPs into CIDR netblocks [\#29](https://github.com/T145/black-mirror/issues/29)
- Add a comprehensive build in the \*.deny format for Unix systems [\#28](https://github.com/T145/black-mirror/issues/28)
- Find a way to handle multiformat lists [\#25](https://github.com/T145/black-mirror/issues/25)
- Be able to include whitelist sources alongside blacklist sources [\#21](https://github.com/T145/black-mirror/issues/21)
- Make a separate blacklist users can update and maintain with their own hosts [\#19](https://github.com/T145/black-mirror/issues/19)
- \[FEATURE\] Support file mirrors [\#9](https://github.com/T145/black-mirror/issues/9)

**Fixed bugs:**

- \[BUG\] Some sources are dead! [\#62](https://github.com/T145/black-mirror/issues/62)
- \[BUG\] Some sources are dead! [\#61](https://github.com/T145/black-mirror/issues/61)
- Dead Source Report [\#60](https://github.com/T145/black-mirror/issues/60)
- Dead Source Report [\#59](https://github.com/T145/black-mirror/issues/59)
- Fix dnsmasq bad domain name errors by converting offenders to Punycode format [\#38](https://github.com/T145/black-mirror/issues/38)
- ut-capitole contains improperly formatted 0.0.0.0 domains [\#32](https://github.com/T145/black-mirror/issues/32)
- Remove erroring sources in dnsmasq [\#26](https://github.com/T145/black-mirror/issues/26)

**Closed issues:**

- https://assets.windscribe.com/extension/ws/malwaredomains.txt [\#50](https://github.com/T145/black-mirror/issues/50)
- Link Checker Report [\#49](https://github.com/T145/black-mirror/issues/49)
- Parse the betterfyi blockerList [\#47](https://github.com/T145/black-mirror/issues/47)
- Use lychee to check for any dead source or README links [\#46](https://github.com/T145/black-mirror/issues/46)
- Investigate I-BlockList [\#37](https://github.com/T145/black-mirror/issues/37)
- Use Public DNS Info as an IPv4 and IPv6 address whitelist [\#36](https://github.com/T145/black-mirror/issues/36)
- Add unique Sheriff53 sources [\#35](https://github.com/T145/black-mirror/issues/35)
- Use Tranco 1M over Alexa 1M? [\#34](https://github.com/T145/black-mirror/issues/34)
- Add Abuse.ch sources [\#33](https://github.com/T145/black-mirror/issues/33)
- Add unique pDNSf sources [\#31](https://github.com/T145/black-mirror/issues/31)
- Add unique, active sources reported from 2016-2018 [\#30](https://github.com/T145/black-mirror/issues/30)
- Investigate threatcrowd's weird files [\#23](https://github.com/T145/black-mirror/issues/23)
- Investigate scafroglia93's sources [\#22](https://github.com/T145/black-mirror/issues/22)
- \[HOSTS\] Add unused sources from the Ultimate Hosts Blacklist [\#18](https://github.com/T145/black-mirror/issues/18)
- \[HOSTS\] Add badmojr's 1Hosts takeover [\#17](https://github.com/T145/black-mirror/issues/17)
- Update the README to show the number of blocked domains on each build [\#16](https://github.com/T145/black-mirror/issues/16)
- Add unique FireHOL lists to the IPv4 list [\#14](https://github.com/T145/black-mirror/issues/14)
- Add unused sources from hl2guide's filterlist [\#11](https://github.com/T145/black-mirror/issues/11)

## [auto-build-20210607](https://github.com/T145/black-mirror/tree/auto-build-20210607) (2021-06-06)

[Full Changelog](https://github.com/T145/black-mirror/compare/auto-build-20210606...auto-build-20210607)

**Closed issues:**

- \[HOSTS\] Add IPv4 and IPv6 addresses from IPverse [\#15](https://github.com/T145/black-mirror/issues/15)

## [auto-build-20210606](https://github.com/T145/black-mirror/tree/auto-build-20210606) (2021-06-05)

[Full Changelog](https://github.com/T145/black-mirror/compare/manual-build-20210603-183810...auto-build-20210606)

**Fixed bugs:**

- \[BUG\] Fix broken sources [\#13](https://github.com/T145/black-mirror/issues/13)
- \[BUG\] Ucapitole output contains non-domains [\#12](https://github.com/T145/black-mirror/issues/12)

## [manual-build-20210603-183810](https://github.com/T145/black-mirror/tree/manual-build-20210603-183810) (2021-06-03)

[Full Changelog](https://github.com/T145/black-mirror/compare/manual-build-20210603-160950...manual-build-20210603-183810)

## [manual-build-20210603-160950](https://github.com/T145/black-mirror/tree/manual-build-20210603-160950) (2021-06-03)

[Full Changelog](https://github.com/T145/black-mirror/compare/a3cbf4a5187c900eef02900afe389e7bbec78aca...manual-build-20210603-160950)

**Implemented enhancements:**

- \[FEATURE\] Use GitHub Actions to publish an archive release [\#10](https://github.com/T145/black-mirror/issues/10)
- \[FIX\] Build around the Energized list to reduce StevenBlack redundancy [\#8](https://github.com/T145/black-mirror/issues/8)
- \[FEATURE\] Have separate IPv4 & IPv6 list versions [\#7](https://github.com/T145/black-mirror/issues/7)
- \[FEATURE\] Use the Alexa Top 1M domain list [\#5](https://github.com/T145/black-mirror/issues/5)

**Closed issues:**

- \[HOSTS\] Blackbird's Windows hosts [\#4](https://github.com/T145/black-mirror/issues/4)
- \[HOSTS\] EnergizedProtection Extensions [\#3](https://github.com/T145/black-mirror/issues/3)
- \[HOSTS\] The Block List Project [\#2](https://github.com/T145/black-mirror/issues/2)
- \[HOSTS\] Windows Spy Blocker extra and update lists [\#1](https://github.com/T145/black-mirror/issues/1)



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
