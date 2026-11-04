# Architecture

- [Targets](#targets)
- [Entry points](#entry-points)
- [Source tree](#source-tree)
- [Where to change what](#where-to-change-what)
- [Open and save flow](#open-and-save-flow)
- [Rules](#rules)

## Targets

| Target | Path | Role |
|---|---|---|
| `NotDefteriCekirdek` | `Sources/NotDefteriCekirdek/` | Shared logic, Foundation only |
| `NotDefteriMac` | `Sources/NotDefteriMac/` | macOS UI, AppKit |
| `NotDefteriLinux` | `Sources/NotDefteriLinux/` | Linux UI, GTK 4 |
| `CGtk` | `Sources/CGtk/` | GTK C bridge |
| `NotDefteri` | `Sources/Calistirici/` | Executable |

```
NotDefteri (Calistirici)
├── NotDefteriMac ───┐
└── NotDefteriLinux ─┼──► NotDefteriCekirdek   # core imports no UI framework
       └── CGtk ─────┘
```

## Entry points

```swift
// Sources/Calistirici/main.swift          ← START: picks the platform
#if os(macOS)
Ana.main()                                 // → NotDefteriMac/App/Ana.swift
#elseif os(Linux)
exit(LinuxUygulamasi.calistir())           // → NotDefteriLinux/App/LinuxUygulamasi.swift
#endif
```

| Starts here | macOS | Linux |
|---|---|---|
| App launch | `App/Ana.swift` | `App/LinuxUygulamasi.swift` |
| Main window | `Editor/Presentation/Pages/NotPenceresi.swift` | `App/LinuxPencere.swift` |
| Editor | `Editor/Presentation/Widgets/NotMetinGorunumu.swift` | `Editor/Presentation/Pages/LinuxEditor.swift` |
| Sidebar | `KenarPanel/Presentation/Widgets/KenarPaneli.swift` | `KenarPanel/Presentation/Widgets/LinuxKenarPaneli.swift` |
| Home page | `AnaSayfa/Presentation/Pages/AnaSayfa.swift` | `AnaSayfa/Presentation/Pages/LinuxAnaSayfa.swift` |
| Menus | `App/Menu.swift` | `App/LinuxMenuler.swift` |
| Dependencies | `NotDefteriCekirdek/BagimlilikKonteyneri.swift` | same |

## Source tree

```
Sources/NotDefteriCekirdek/                 # CORE: no AppKit, no GTK; testable on both platforms
├── BagimlilikKonteyneri.swift              # START: wires repositories → use cases
├── Core/
│   ├── Error/                              # Exceptions (thrown), Failure (returned in Result)
│   ├── UseCase/                            # UseCase protocol: callAsFunction(input) -> output
│   └── Util/                               # CHANGE: constants (Sabitler), settings (Ayarlar), file names
└── Features/
    ├── Editor/
    │   ├── Domain/
    │   │   ├── Entities/                   # blocks, tables, semantic attributes
    │   │   └── UseCases/                   # CHANGE: Enter rules, code help, paste, highlighting
    │   └── Data/Models/                    # CHANGE: Markdown ⇄ text, HTML/PDF export
    ├── Sayfa/                              # pages
    │   ├── Domain/
    │   │   ├── Entities/Sayfa.swift        # page = raw Markdown + metadata + body
    │   │   ├── Repositories/               # SayfaDeposu protocol
    │   │   └── UseCases/                   # START: SayfayiAc (open), SayfayiKaydet (save)
    │   └── Data/
    │       ├── DataSources/                # CHANGE: disk I/O, tree, order, trash, history, links
    │       ├── Models/
    │       └── Repositories/               # SayfaDeposuImpl
    └── AnaSayfa/Data/                      # Home page data, search cache

Sources/NotDefteriMac/                      # macOS UI (same layout under NotDefteriLinux/)
├── App/                                    # START: launch, menus, theme, shortcuts window
└── Features/
    ├── Editor/Presentation/
    │   ├── Pages/                          # NotPenceresi + one extension file per topic
    │   └── Widgets/                        # text view, title bar, panels, finder, block menu
    ├── KenarPanel/Presentation/Widgets/    # sidebar: tree, search, drag & drop, trash
    └── AnaSayfa/Presentation/Pages/        # Home page

Tests/
├── NotDefteriCekirdekTests/                # core, runs on both platforms
├── NotDefteriMacTests/
└── NotDefteriLinuxTests/                   # needs a display (xvfb-run)
```

## Where to change what

Paths are relative to each target's `Features/` folder unless they start with `App/` or `Core/`.

| Feature | Core | macOS | Linux |
|---|---|---|---|
| Markdown format | `Editor/Data/Models/MarkdownCevirici.swift` | `Editor/Presentation/Widgets/MacBelgeAdaptoru.swift` | `Editor/Presentation/Widgets/LinuxBelgeAdaptoru.swift` |
| Block types, callouts | `Editor/Domain/Entities/MetinBlogu.swift` | `NotMetinGorunumu+Bloklar.swift`, `+UyariKutusu.swift` | `LinuxKodVeUyari.swift` |
| Enter / Backspace rules | `Editor/Domain/UseCases/YapiEnterKurali.swift` | `NotMetinGorunumu+Bloklar.swift` | `LinuxEditor.swift` |
| `/` block menu | — | `BlokMenusu.swift` | `LinuxBlokMenusu.swift` |
| Code blocks | `KodVurgulayici.swift`, `KodYazimYardimi.swift` | `NotMetinGorunumu+KodBlogu.swift`, `+KodYazimi.swift` | `LinuxKodVeUyari.swift` |
| Tables | `Tablo.swift`, `TabloModeli.swift`, `TabloHucreleri.swift` | `NotYerlesimYoneticisi.swift` | `LinuxTablolar.swift` |
| Paste | `YapistirmaBicimlendirme.swift` | `NotPenceresi+Yapistirma.swift` | `LinuxEditor.swift` |
| Page links `[[ ]]` | `Sayfa/Data/DataSources/SayfaBaglantilari.swift` | `NotMetinGorunumu+SayfaBaglantilari.swift` | `LinuxBulucu.swift` |
| Images | `Core/Util/DosyaAdi.swift` | `ResimEki.swift`, `NotPenceresi+Gorsel.swift` | `LinuxGorseller.swift` |
| Folding | — | `NotMetinGorunumu+Katlama.swift` | `LinuxKatlama.swift` |
| Table of contents | — | `IcindekilerPaneli.swift` | `LinuxIcindekiler.swift` |
| Quick finder | `Core/Util/MetinNormallestirme.swift` | `HizliBulucu.swift` | `LinuxBulucu.swift` |
| Page tree, order | `SayfaAgaci.swift`, `SayfaSirasi.swift` | `KenarPaneli+AgacVeriKaynagi.swift`, `+SurukleBirak.swift` | `LinuxKenarPaneli.swift` |
| Sidebar search | `Core/Util/MetinNormallestirme.swift` | `KenarPaneli+Arama.swift` | `LinuxKenarPaneli.swift` |
| Autosave | `NotKaydedici.swift`, `SayfayiKaydet.swift` | `NotPenceresi+Kaydetme.swift` | `LinuxEditor.swift` |
| Page history | `SayfaGecmisi.swift` | `GecmisPaneli.swift` | `LinuxGecmis.swift` |
| Trash | `CopKutusu.swift` | `CopKutusuPaneli.swift` | `LinuxCopKutusu.swift` |
| Export | `MarkdownDisaAktar.swift`, `HtmlCevirici.swift` | `NotPenceresi+DisaAktar.swift` | `LinuxDisaAktar.swift` |
| Page files | `SayfaDosyalari.swift` | `SayfaDosyalariAlani.swift` | `LinuxSayfaDosyalari.swift` |
| Templates | `Sablonlar.swift` | `NotPenceresi+AnaSayfa.swift` | `LinuxAnaSayfa.swift` |
| Home page | `AnaSayfa/Data/AnaSayfaVerisi.swift` | `AnaSayfa.swift` | `LinuxAnaSayfa.swift` |
| Title bar, window snapping | — | `BaslikCubugu.swift`, `PencereYerlestirici.swift` | `App/LinuxPencere.swift` |
| Themes | `Core/Util/Sabitler.swift` | `App/Tema.swift` | `App/LinuxTema.swift` |
| Shortcuts | — | `App/Menu.swift`, `NotPenceresi+Pencere.swift` | `App/LinuxMenuler.swift` |
| Settings | `Core/Util/Ayarlar.swift` | — | — |
| Notes folder | `Sayfa/Data/DataSources/DosyaSistemi.swift` | — | — |

## Open and save flow

```swift
// Open                                    ← START: NotPenceresi+Not.swift / LinuxEditor.swift
let sayfa = BagimlilikKonteyneri.paylasilan.sayfayiAc(url)        // Result<Sayfa, Basarisizlik>
//   SayfayiAc → SayfaDeposu (protocol) → SayfaDeposuImpl → SayfaDosyaKaynagi (disk)
//   Markdown parse is cached (LRU); reopening a large page skips parsing.

// Save                                    ← START: NotPenceresi+Kaydetme.swift / LinuxEditor.swift
BagimlilikKonteyneri.paylasilan.sayfayiKaydet(.init(...))
//   SayfayiKaydet → NotKaydedici.yaz → SayfaGecmisi.kaydet (page history)
```

## Rules

| Rule | Detail |
|---|---|
| Logic goes in core | No AppKit or GTK in `NotDefteriCekirdek` |
| UI goes in `Presentation/` | `Pages/` for windows, `Widgets/` for views |
| Large types split by topic | `Type+Topic.swift` |
| Errors | Throw `DosyaIstisnasi` in data, return `Basarisizlik` from use cases |
| New dependency | Add it in `BagimlilikKonteyneri` |
| Decisions | `06_Metadata/Mimari-Kararlar.md` |
