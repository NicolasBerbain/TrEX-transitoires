# TrEX — Provenance des prises Iowa

Accès : 26 décembre 2026 (UTC). Constitution : Academia Co-scientist.

## Source et réutilisation

- Collection : **University of Iowa Musical Instrument Samples**, créée par **Lawrence Fritts**, Director of the Electronic Music Studios / Professor of Composition, University of Iowa.
- Index flûte : https://theremin.music.uiowa.edu/MIS-Pitches-2012/MISFlute2012.html
- Conditions : https://theremin.music.uiowa.edu/MIS.html

Extrait exact des conditions consultées :

> “Since 1997, these recordings have been freely available on this website and may be downloaded and used for any projects, without restrictions.”

La page invite à informer Lawrence Fritts des usages et à soutenir la collection ; aucune licence Creative Commons spécifique n’est indiquée. Les extraits sont redistribués ici sous cette permission de la source, sans revendication de droits exclusifs ni condition restrictive ajoutée. Conserver l’attribution et ce fichier est recommandé pour la traçabilité.

## Métadonnées et limites

Les en-têtes des **24 fichiers retenus** indiquent AIFF PCM signé, stéréo, 24 bits, **44 100 Hz**. La désignation source porte `ff`, `vib` ou `nonvib` et la hauteur ; ces étiquettes ne sont pas vérifiées par un test perceptif ou une estimation de F0. L’index en ligne emploie `.aiff` pour l’affichage, tandis que les membres ZIP se terminent par `.aif`.

Le tableau de la page flûte (Sonja Feig, avril 2000, mono 16 bits/44,1 kHz) n’est pas cohérent avec ces fichiers stéréo 24 bits. Le texte général post-2011 parle de 96 kHz et d’autres microphones. **Interprète, date de session, microphone et placement des prises sélectionnées non établis de façon certaine** ; ne pas attribuer automatiquement à ces fichiers le tableau ancien ou le protocole général. Les conditions générales évoquent une chambre anéchoïque pour les instruments hors piano, mais l’audio édité ne permet pas ici d’isoler source, salle et traitement.

## Archives téléchargées

Les fichiers de métadonnées `__MACOSX/._…` ont été exclus du compte audio. Les ZIP téléchargés et les 53 notes non retenues n’ont pas été ajoutés aux livrables. Ils restent accessibles aux URL ci-dessous.

### vib

- URL : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- Taille téléchargée : **13,451,616 octets**.
- SHA-256 ZIP : `abfb6b465f41058222f129f3ac59c6c6f0a1b90ffec8793e721494bbf3db9512`.
- Nombre de membres audio AIFF : **38**.

### nonvib

- URL : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- Taille téléchargée : **13,139,430 octets**.
- SHA-256 ZIP : `a4451b3459cd137892e0a2986fdda7fa4cce5b782d8bd53d8b0cc6f2acc3fc41`.
- Nombre de membres audio AIFF : **39**.

## Sélection et transformations

Sélection systématique : C4/E4/G4/B4, C5/E5/G5/B5, C6/E6/G6/B6. Les 12 hauteurs sont présentes dans les deux séries ; C7 n’est pas apparié dans le corpus. Le choix ne dépend pas d’un score de qualité ni d’une présélection auditive.

**Transformation unique :** AIFF PCM24 grand-boutiste → WAV PCM24 petit-boutiste. Aucun échantillon supprimé ou ajouté ; aucun gain, filtre, fondu, rééchantillonnage ou mélange des canaux. Les WAV sont les notes publiées intégrales, et non des coupes rapprochées autour de l’attaque. Le contrôle de conversion a vérifié l’identité des triplets d’octets après inversion d’endianité, ainsi que le nombre de trames et les paramètres WAV pour les 24 prises.

**Contrôle des frontières :** inspection visuelle et marges numériques réalisées ; écoute humaine **non effectuée**. Des indices de fondu/silence numérique dans les prises publiées empêchent de certifier l’absence de troncature en amont. Les lecteurs et champs d’annotation sont préparés pour ce contrôle restant.

## Traçabilité par prise

Chaque ligne est aussi disponible dans la feuille `Provenance` du classeur ; les SHA-256 de source portent sur le membre AIFF décompressé, non sur les métadonnées macOS.

### C4_nonvib

- Membre ZIP : `Flute.nonvib.ff.C4.stereo.aif` (655072 octets, 109070 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `0ac77e304c0c9e86fb823d6d04bf13596d4900f8a36f705c4cb5bf87cb72eab7`.
- WAV local : [Flute.nonvib.ff.C4.stereo.wav](extraits/Flute.nonvib.ff.C4.stereo.wav).
- WAV SHA-256 : `1db3ba5865bdaece8493171b157483f2b9530043c4c57d61c6fd765f33a82c7f`.

### C4_vib

- Membre ZIP : `Flute.vib.ff.C4.stereo.aif` (621130 octets, 103413 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `792ab3e0fa329cb27b40b8ce2ed529be2779f6c3be029df5fed99e35c4f61a15`.
- WAV local : [Flute.vib.ff.C4.stereo.wav](extraits/Flute.vib.ff.C4.stereo.wav).
- WAV SHA-256 : `18d839c8de86ee8c1c4d180bf8c3a96a25f74953c180aba7ea70ad377b044f23`.

### E4_nonvib

- Membre ZIP : `Flute.nonvib.ff.E4.stereo.aif` (729310 octets, 121443 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `7997629e4baf39478ddfdc6c0c0d31ac39584c62c0af8c9d32c52b68ec74ca64`.
- WAV local : [Flute.nonvib.ff.E4.stereo.wav](extraits/Flute.nonvib.ff.E4.stereo.wav).
- WAV SHA-256 : `dba0ff12a2d3197f3038c44d31071f64496a30d91c1f379c3899ff158171ee74`.

### E4_vib

- Membre ZIP : `Flute.vib.ff.E4.stereo.aif` (616882 octets, 102705 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `5550b3ae9b96a4f74d3af3e985ae4b10c2402c4099c8c603bbbabb47e57c2071`.
- WAV local : [Flute.vib.ff.E4.stereo.wav](extraits/Flute.vib.ff.E4.stereo.wav).
- WAV SHA-256 : `40c6e959b349ce680f6077ce0cfcfc03546a5126b82f754fdcd4acc1dd5d78da`.

### G4_nonvib

- Membre ZIP : `Flute.nonvib.ff.G4.stereo.aif` (737800 octets, 122858 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `3236f6f28e438d8b4b488d3ccc8bd882a3326eb68d8b7e529f61bd3a980eb431`.
- WAV local : [Flute.nonvib.ff.G4.stereo.wav](extraits/Flute.nonvib.ff.G4.stereo.wav).
- WAV SHA-256 : `e4236499ccc6d57053e8998ce163ce66aaa708a4dc491fb243c0e6a7bf0a9c48`.

### G4_vib

- Membre ZIP : `Flute.vib.ff.G4.stereo.aif` (654004 octets, 108892 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `fb933a50f768cfe1965ca641d5f48f1610fefd6958f3abace3464816663823c3`.
- WAV local : [Flute.vib.ff.G4.stereo.wav](extraits/Flute.vib.ff.G4.stereo.wav).
- WAV SHA-256 : `2bb5201a425553a2b692f5b698e2cdc4b742393b8af4374cfcb62a634b866930`.

### B4_nonvib

- Membre ZIP : `Flute.nonvib.ff.B4.stereo.aif` (654010 octets, 108893 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `2d50a58818514cab5b99b8b70ad39375a31bfe907e9ce81da18e144cc8b3ec56`.
- WAV local : [Flute.nonvib.ff.B4.stereo.wav](extraits/Flute.nonvib.ff.B4.stereo.wav).
- WAV SHA-256 : `fdd7a9e792336bf22e2764c2edff1f291d615461e8981d9325a9290a2d7b7cf2`.

### B4_vib

- Membre ZIP : `Flute.vib.ff.B4.stereo.aif` (675220 octets, 112428 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `17d3892e58e88c7483832cf30f43f56ce51e287430ca956a704b5a3dc09c873b`.
- WAV local : [Flute.vib.ff.B4.stereo.wav](extraits/Flute.vib.ff.B4.stereo.wav).
- WAV SHA-256 : `acaaf385c0dff81936bf64ee1d27d6d1936ac7c943ba288676f4efac55ea08f6`.

### C5_nonvib

- Membre ZIP : `Flute.nonvib.ff.C5.stereo.aif` (656134 octets, 109247 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `b2d28d713dd35f73392055f272bd64de64cc01ac8fec902a0ea60a6495682336`.
- WAV local : [Flute.nonvib.ff.C5.stereo.wav](extraits/Flute.nonvib.ff.C5.stereo.wav).
- WAV SHA-256 : `a87a40017e91b04160f1158db88746ffd211112cda87d6bd338c976b19c7a345`.

### C5_vib

- Membre ZIP : `Flute.vib.ff.C5.stereo.aif` (720832 octets, 120030 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `117350c61ae5e385b85911dc1334f26f60441705314c250dd3a576bbc305c62f`.
- WAV local : [Flute.vib.ff.C5.stereo.wav](extraits/Flute.vib.ff.C5.stereo.wav).
- WAV SHA-256 : `c742d303a70281955fcbf7293d1079638151c9c7cc456ec83606f2b0bc580e93`.

### E5_nonvib

- Membre ZIP : `Flute.nonvib.ff.E5.stereo.aif` (657190 octets, 109423 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `096e3817e145ec62427f02cbc6cc3d563b095b20e6198270731f89f798157a07`.
- WAV local : [Flute.nonvib.ff.E5.stereo.wav](extraits/Flute.nonvib.ff.E5.stereo.wav).
- WAV SHA-256 : `5901cc819ea3a4cdcec6e59e38d80a37f9fca7cd7ed7d1d2e6e30bde30211db9`.

### E5_vib

- Membre ZIP : `Flute.vib.ff.E5.stereo.aif` (713404 octets, 118792 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `e114fae31406d7d9ec4a34e029899eb2827c0438899c619b03e75152a5aae295`.
- WAV local : [Flute.vib.ff.E5.stereo.wav](extraits/Flute.vib.ff.E5.stereo.wav).
- WAV SHA-256 : `5ddac1976240230a006b7e5832505d841822410a37176cad1fee969d6d24456e`.

### G5_nonvib

- Membre ZIP : `Flute.nonvib.ff.G5.stereo.aif` (641278 octets, 106771 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `5e6499a84e10e11caaa0882cecc2d045b0b198d429cb8d7f7eadf05d959bb2a3`.
- WAV local : [Flute.nonvib.ff.G5.stereo.wav](extraits/Flute.nonvib.ff.G5.stereo.wav).
- WAV SHA-256 : `d8faf9fdbd5ecd863fcd8325eae0e70f21f5d1658de9fb4e1a29fec351995660`.

### G5_vib

- Membre ZIP : `Flute.vib.ff.G5.stereo.aif` (683710 octets, 113843 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `ee7a80ab9b74fd3bafedc798eacd860e9a0cc7114ebb2512a65b6cc330da1219`.
- WAV local : [Flute.vib.ff.G5.stereo.wav](extraits/Flute.vib.ff.G5.stereo.wav).
- WAV SHA-256 : `a191c1751830a5d181eaf0c219746fa2b69a48da7fd5247cb760faef111a8ad1`.

### B5_nonvib

- Membre ZIP : `Flute.nonvib.ff.B5.stereo.aif` (547942 octets, 91215 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `304beb90c6ebf4ee9962c70158ebff389cf356c5717322deb0f515655150398b`.
- WAV local : [Flute.nonvib.ff.B5.stereo.wav](extraits/Flute.nonvib.ff.B5.stereo.wav).
- WAV SHA-256 : `7a3ed7824e09211f32cdbf3d25bdf377d26c5ad359bef9e39536f8d026c8e72a`.

### B5_vib

- Membre ZIP : `Flute.vib.ff.B5.stereo.aif` (672454 octets, 111967 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `d14c5c93768ba1586e9aff421ac299bfa35e32f4e0067261b22dcf7ea61dcb5e`.
- WAV local : [Flute.vib.ff.B5.stereo.wav](extraits/Flute.vib.ff.B5.stereo.wav).
- WAV SHA-256 : `2614fe9e9bb78991d68a4fd2d946705f2bf7c61b873d41d2d1b105c14db76619`.

### C6_nonvib

- Membre ZIP : `Flute.nonvib.ff.C6.stereo.aif` (542644 octets, 90332 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `539ce65d28705f2d7ac9df3f14350ecd6129d30c45fbf24f4b4eece59f5df041`.
- WAV local : [Flute.nonvib.ff.C6.stereo.wav](extraits/Flute.nonvib.ff.C6.stereo.wav).
- WAV SHA-256 : `e2a35f574608a15514bd81b28b822fe1978e1be2f1823016be92112c7f6146ba`.

### C6_vib

- Membre ZIP : `Flute.vib.ff.C6.stereo.aif` (640216 octets, 106594 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `c1b00c7254349b8d7040048089f07f83b8681337956d8337e39aab1795ae5359`.
- WAV local : [Flute.vib.ff.C6.stereo.wav](extraits/Flute.vib.ff.C6.stereo.wav).
- WAV SHA-256 : `8a73f998947a169808e0b82847fba764f061c4e0dcba577503b461de69247065`.

### E6_nonvib

- Membre ZIP : `Flute.nonvib.ff.E6.stereo.aif` (623248 octets, 103766 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `2c1d9a905c95415c41e3675deb087daabe655f8f6d84a2143d725194accd9be2`.
- WAV local : [Flute.nonvib.ff.E6.stereo.wav](extraits/Flute.nonvib.ff.E6.stereo.wav).
- WAV SHA-256 : `a537a913ae9efd2c2713b2358446ea455265ab2aa937d994128fa186f9e7afc2`.

### E6_vib

- Membre ZIP : `Flute.vib.ff.E6.stereo.aif` (693250 octets, 115433 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `546bc485acbd49278f79ce24255ac3d9ea1b6dfea710e1a36b2d8bfe9765b23d`.
- WAV local : [Flute.vib.ff.E6.stereo.wav](extraits/Flute.vib.ff.E6.stereo.wav).
- WAV SHA-256 : `250e5592a2c3b6314522d862c5fdb2ee3ac9d06c8dfba37f173660482ab8d7dd`.

### G6_nonvib

- Membre ZIP : `Flute.nonvib.ff.G6.stereo.aif` (579760 octets, 96518 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `d55565ce5518761b773e7a00fd45ca07e8658634fd1086809c350f07380e4803`.
- WAV local : [Flute.nonvib.ff.G6.stereo.wav](extraits/Flute.nonvib.ff.G6.stereo.wav).
- WAV SHA-256 : `84dec29d13263947418de1551bdedd5d52224d659dc87ba805d51febd881e25a`.

### G6_vib

- Membre ZIP : `Flute.vib.ff.G6.stereo.aif` (687952 octets, 114550 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `44150bc82c6781fe403ccdbc37915f918b1df923a0b37bfda5c16f6770510ded`.
- WAV local : [Flute.vib.ff.G6.stereo.wav](extraits/Flute.vib.ff.G6.stereo.wav).
- WAV SHA-256 : `61404afe7b0fdc4ec9f588deb34e12e8faf891028cd9093b6b8479604d663a39`.

### B6_nonvib

- Membre ZIP : `Flute.nonvib.ff.B6.stereo.aif` (689008 octets, 114726 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.nonvib.ff.stereo.zip
- AIFF source SHA-256 : `cdd2eae71c5867bd19cef2d2f70737b52f981057ceb517468050a84ff83d03f2`.
- WAV local : [Flute.nonvib.ff.B6.stereo.wav](extraits/Flute.nonvib.ff.B6.stereo.wav).
- WAV SHA-256 : `b10eb9cfc75b1176f8aa856fbd7c6dff390f847562f503ebb352f0bcc339ff31`.

### B6_vib

- Membre ZIP : `Flute.vib.ff.B6.stereo.aif` (614764 octets, 102352 trames).
- Série/URL ZIP : https://theremin.music.uiowa.edu/sound%20files/MIS%20Pitches%20-%202014/Woodwinds/Flute/Flute.vib.ff.stereo.zip
- AIFF source SHA-256 : `53493f75f56de67a8e392d9a2efb0209d9d7657ece26de7762b1733b5c4d96e1`.
- WAV local : [Flute.vib.ff.B6.stereo.wav](extraits/Flute.vib.ff.B6.stereo.wav).
- WAV SHA-256 : `2caa0deb1feb876c3d32f366d171d785bffc34a5e43df4856953ce8ac3ad2c52`.

## Méthode TrEX lue

- Fichier : `co-scientist-outputs/Visualiser le mouvement expressif des phrases enregistrées/TrEX-indicateurs-acoustiques.md`.
- Date du document : 25 décembre 2026.
- SHA-256 : `946ad3844e79c73a1ff13bd675a9f7102d6d02177b37fb3de4984c70f05b547d`.
- Application : noyau I01/I02/I04/I05 ; repères visuels provisoires, références locales séparées, pourcentages en amplitude, états de non-mesure et sensibilité explicités dans le classeur et la note.

Aucune validité de mesure sur téléphone, qualité musicale ou correspondance perceptive n’est déduite de ce corpus ff.
