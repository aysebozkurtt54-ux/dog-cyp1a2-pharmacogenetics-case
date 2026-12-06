# Köpeklerde *CYP1A2* c.1117C>T: ilacı yıkamayan enzim

Bu çalışma, **farmakogenetiği** veteriner hekimlikten bir örnekle anlatan küçük bir biyoinformatik projesidir. Konu, köpeklerde ilaç yıkan **CYP1A2** enziminde görülen tek bazlık bir DNA değişimi. Bu değişim enzimi tamamen işlevsiz bırakır. Mutasyonu iki kopya taşıyan köpekler bazı ilaçları yıkamaz ve aynı dozda kanlarında çok daha yüksek ilaç düzeyleri oluşur.

Proje iki bölümden oluşur:
1. Farmakogenetik, CYP1A2 enzimi, mutasyonun patogenezi ve örnek vaka (bu dosyada).
2. Mutasyonun referans dizi üzerinde bilgisayar ortamında (*in silico*) oluşturulması, enzime etkisinin gösterilmesi ve yayımlanmış verilerin görselleştirilmesi (kod defterinde).

> Eğitim amaçlı bir çalışmadır. Hiçbir hayvan dizilenmemiştir ve sonuçlar klinik karar için kullanılamaz.

---

## Farmakogenetik nedir?

Aynı ilaç aynı dozda verildiğinde bazı bireylerde beklenen etkiyi gösterir, bazılarında etkisiz kalır, bazılarında ise yan etkiye yol açar. Bu farkların bir bölümü genetiktir. **Farmakogenetik**, ilaç yanıtını etkileyen genetik varyantları inceler. Amaç, tedaviden önce bireyin genotipine bakarak doğru ilacı ve dozu seçmektir.

İlaç yanıtında en önemli rolü **ilacı yıkan enzimler** oynar. Bu enzimlerin başında karaciğerdeki **sitokrom P450 (CYP)** ailesi gelir. Genetik farklara göre bireyler üç gruba ayrılır:

| Grup | Enzim | İlaca ne olur? | Klinik sonuç | Yaklaşım |
|---|---|---|---|---|
| **Yavaş metabolizör** | Az çalışır ya da hiç çalışmaz | Yıkılamaz, kanda birikir | Toksisite riski | Doz azaltılır ya da alternatif ilaç seçilir |
| **Normal metabolizör** | Normal çalışır | Beklenen hızda yıkılır | Beklenen etki | Standart doz |
| **Çok hızlı metabolizör** | Fazla çalışır | Çok hızlı yıkılır | Düşük etki, yanıtsızlık | Doz artırılır ya da farklı ilaç seçilir |

İnsandaki en bilinen örnekler CYP2D6 (reçeteli ilaçların %20–25'ini yıkar) ve TPMT'dir (lösemi tedavisindeki tiyopürinleri yıkar). Bu projedeki köpek CYP1A2 örneği **yavaş metabolizör** grubuna girer.

## CYP1A2 enzimi ne işe yarar?

- **Ailesi:** Sitokrom P450 ailesinin bir üyesidir. Köpekte 512 amino asitten oluşur.
- **Yeri:** Başta karaciğer olmak üzere hücrelerin endoplazmik retikulumunda bulunur.
- **Görevi:** Yağda çözünen ilaçları ve yabancı maddeleri oksitler (faz I metabolizma). Böylece bu maddeler suda daha iyi çözünür, vücuttan daha kolay atılır ve çoğu zaman etkisini yitirir.
- **Nasıl çalışır?** Enzimin merkezinde demir içeren bir **hem** grubu bulunur. Oksidasyon tepkimesini bu demir yapar. Hem, enzime proteinin sonuna yakın, korunmuş bir bölgedeki bir **sistein** üzerinden bağlanır. Köpek CYP1A2'de bu bölge 447–456. amino asitlerdedir ve hemi tutan amino asit 454. sıradaki sisteindir (C454).
- **Köpekte yıktığı maddeler:** kafein, teofilin, fenasetin, omeprazol gibi.

## Mutasyon: c.1117C>T (p.R373\*)

| | |
|---|---|
| **Gen** | *CYP1A2* (köpek, 30. kromozom) |
| **DNA değişimi** | Kodlayan dizinin 1117. bazında C → T (4. ekzon) |
| **Kodon değişimi** | 373. kodon: CGA (arginin) → TGA (**dur kodonu**) |
| **Protein değişimi** | p.R373\*: enzim 512 yerine 372 amino asitte kesilir |
| **Mutasyon tipi** | Nonsense (anlamsız) mutasyon: tek baz değişimi bir amino asit kodonunu dur kodonuna çevirir |
| **Kalıtım** | Enzim yalnızca iki kopya mutant taşıyan köpeklerde (T/T) hiç üretilmez. Tek kopya taşıyanlarda (C/T) enzim miktarı azalabilir. |

## Patogenez: DNA'dan kliniğe

![Şekil 1](sekil1_patogenez.png)

1. **DNA:** *CYP1A2* geninde tek bir C, T'ye dönüşür.
2. **mRNA:** 373. kodon CGA yerine UGA olarak okunur. Bu bir dur kodonudur.
3. **Protein:** Ribozom 373. kodonda durur. 512 amino asitlik enzim yerine 372 amino asitlik kısa bir parça oluşur. Son 140 amino asit, yani hem bağlanma bölgesi, hiç üretilmez.
4. **Enzim:** Hemi tutacak sistein olmadığı için enzim hem bağlayamaz ve oksidasyon yapamaz. Kısa parça büyük olasılıkla hücrede yıkılır; T/T köpeklerin karaciğerinde CYP1A2 proteini saptanamamıştır.
5. **İlaç:** CYP1A2 ile yıkılan ilaçlar karaciğerde yıkılamaz. Kandaki ilaç düzeyi yükselir ve ilaç vücutta daha uzun kalır.
6. **Klinik:** Köpek yavaş metabolizör olur. Normal dozda bile ilaç düzeyleri toksik sınıra yaklaşabilir. Bu köpeklerde doz azaltılması ya da başka bir enzimle yıkılan bir ilacın seçilmesi gerekebilir.

## Örnek vaka: aynı doz, farklı ilaç düzeyi

Bu mutasyonun etkisi bir hasta vakasında değil, laboratuvar beagle'larıyla yapılan ilaç çalışmalarında gösterilmiştir.

**Durum:** İlaç firmaları yeni ilaçları beagle köpeklerinde dener. Japonya'daki araştırmacılar, bazı beagle'ların aynı ilaç adayını diğerlerinden çok daha yavaş yıktığını fark etti. Köpekler ilacı yıkma hızına göre iki gruba ayrıldı: **normal metabolizörler (EM)** ve **yavaş metabolizörler (PM)**.

**Neden CYP1A2'den şüphelenildi?** Yavaş yıkılan ilaç adayının CYP1A2 tarafından yıkıldığı biliniyordu. Yavaş metabolizör köpeklerin *CYP1A2* geni dizilendi ve hepsinde aynı değişim iki kopya hâlinde bulundu: c.1117C>T (Mise ve ark., 2004).

**İlaç düzeyleri:** 10 erkek beagle'a aynı ilaç adayı ağızdan 0,3 mg/kg verildi (5 normal, 5 yavaş metabolizör):

| | Normal metabolizör (EM) | Yavaş metabolizör (PM) | Fark |
|---|---|---|---|
| En yüksek kan düzeyi (Cmax) | 3,2 ± 1,5 ng/mL | 24,0 ± 14,8 ng/mL | **7,5 kat** |
| Toplam ilaç maruziyeti (AUC) | 2,8 ± 1,6 sa·ng/mL | 27,2 ± 20,2 sa·ng/mL | **9,7 kat** |

*Kaynak: ABD patenti US7399587, Örnek 7.*

![Şekil 4](sekil4_ilac_duzeyi.png)

**Vakadan çıkan ders:** Aynı ırk, aynı doz, aynı ilaç. Tek bir baz farkı yüzünden bazı köpeklerin kanında ilaç neredeyse 10 kat yüksek çıktı. Bu fark klinikte toksisite, araştırmada ise yanıltıcı sonuçlar anlamına gelir.

## Ne kadar yaygın?

| Çalışma | Köpekler | C/C (normal) | C/T (taşıyıcı) | T/T (enzim yok) |
|---|---|---|---|---|
| ABD patenti US7399587 | 65 beagle | 25 (%38) | 29 (%45) | 11 (%17) |
| Gonzales Zamora ve ark. 2025 | 58 köpek karaciğeri, çeşitli ırklar | 46 (%79) | 11 (%19) | 1 (%2) |
| Mise ve ark. 2004 | 149 beagle | | | %10'dan fazla |

- Beagle'larda mutant alel sıklığı yaklaşık **%39**. Yani yaklaşık **her 6 beagle'dan biri** enzimi hiç üretmiyor.
- Mutasyon İrlanda kurt köpeği, Huntaway ve Yeni Zelanda çoban köpeğinde de bildirilmiştir.

![Şekil 5](sekil5_genotip_dagilimi.png)

## Analiz bulguları

| Özellik | Normal | Mutant |
|---|---|---|
| Referans kayıt | NM_001008720.1 | |
| 373. kodon | CGA (arginin) | TGA (dur) |
| Enzim uzunluğu | 512 amino asit | 372 amino asit |
| Hem bağlanma bölgesi | FGMGKRRCIG (447–456), C454 | Yok |
| Kaybolan kısım | | 140 amino asit (%27,3) |

İlk 372 amino asit iki enzimde de aynı. Fark, mutant enzimin hem bağlanma bölgesine ulaşmadan bitmesi. Enzim yarısından fazlasını korusa da, tepkimeyi yapan hemi bağlayamadığı için tamamen işlevsizdir. İki enzimin tam dizisi kod defterinde yazdırılır ve `enzim_karsilastirma.txt` dosyasına kaydedilir.

![Şekil 2](sekil2_kodon_karsilastirma.png)

![Şekil 3](sekil3_enzim_haritasi.png)

## Klinik anlamı

- **Veteriner hekimlikte:** CYP1A2 ile yıkılan ilaçlar (örneğin bronkodilatör teofilin) T/T köpeklerde normalden yüksek düzeylere ulaşabilir. Bu henüz klinik vakalarla gösterilmemiştir, ama mekanizma aynıdır. Yatkın ırklarda bu ilaçlar kullanılırken dikkatli olunmalıdır.
- **İlaç araştırmalarında:** Beagle'lar ilaç güvenliliği çalışmalarında en sık kullanılan köpek ırkıdır. Genotipi bilinmeyen köpekler ilaç düzeylerinde büyük bireysel farklara ve yanlış toksisite sonuçlarına yol açabilir. Bu yüzden çalışmalardan önce genotipleme önerilir.
- **Genotip tek başına yeterli değildir:** Yaş, beslenme, karaciğer hastalığı ve aynı anda kullanılan diğer ilaçlar da ilaç yanıtını etkiler.

## İki vaka: enzim ve taşıyıcı

Bu proje, köpeklerde *MDR1* mutasyonunu inceleyen önceki projenin devamıdır. İki örnek farmakogenetiğin iki farklı yolunu gösterir:

| | CYP1A2 (bu proje) | MDR1 (önceki proje) |
|---|---|---|
| Bozulan protein | İlacı yıkan **enzim** | İlacı beyinden dışarı atan **taşıyıcı pompa** |
| Mutasyon | Tek baz değişimi (C>T), erken dur kodonu | 4 baz silinmesi, çerçeve kayması |
| İlaca ne olur? | Karaciğerde yıkılamaz, kanda birikir | Beyne geçer, beyinde birikir |
| Sonuç | Yüksek kan düzeyi, toksisite riski | Nörotoksisite |
| Yatkın ırklar | Beagle | Collie, Australian Shepherd ve diğer çoban ırkları |

## Nasıl çalıştırılır?

1. `Kopek_CYP1A2_farmakogenetik_analizi.ipynb` dosyasını [Google Colab](https://colab.research.google.com/)'da açın.
2. Kurulum hücresindeki `Entrez.email` satırına kendi e-posta adresinizi yazın.
3. Tüm hücreleri sırayla çalıştırın (yaklaşık 1 dakika). İnternet bağlantısı gerekir.

Sonuçlar Google Drive'da **`farmagentik_vaka_CYP1A2_kopek`** klasörüne kaydedilir. Klasör yoksa otomatik oluşturulur.

Gereksinimler: Python 3, `biopython`, `matplotlib`. Colab'da Biopython ilk hücrede otomatik olarak kurulur.

## Dosyalar

```
farmagentik_vaka_CYP1A2_kopek/
├── Kopek_CYP1A2_farmakogenetik_analizi.ipynb    # analiz defteri
├── README.md
├── kopek_CYP1A2_CDS_NM_001008720.1.fasta         # normal kodlayan dizi
├── kopek_CYP1A2_c1117T_mutant_CDS.fasta          # in silico mutant dizi
├── kopek_CYP1A2_normal_enzim.fasta               # 512 aa normal enzim
├── kopek_CYP1A2_mutant_enzim.fasta               # 372 aa kısa enzim
├── enzim_karsilastirma.txt                       # iki enzimin dizisi ve karşılaştırması
├── ozet.txt
├── sekil1_patogenez.png
├── sekil2_kodon_karsilastirma.png
├── sekil3_enzim_haritasi.png
├── sekil4_ilac_duzeyi.png
└── sekil5_genotip_dagilimi.png
```

## Sınırlamalar

- Mutant dizi, referans diziye bilgisayar ortamında uygulanmış bir değişimdir. Hiçbir köpeğin dizisi kullanılmamıştır.
- Farmakokinetik ve genotip verileri yayımlanmış kaynaklardan alınmıştır, bu çalışmada ölçülmemiştir. Farmakokinetik çalışması 10 köpekle yapılmış küçük bir çalışmadır ve test edilen madde klinikte kullanılan bir ilaç değildir.
- Hem bağlanma bölgesi, PROSITE kalıbına göre diziden tahmin edilmiştir.

## Kaynaklar

1. Selzer PM, Marhöfer RJ, Koch O. *Applied Bioinformatics*. Bölüm 4.6, Genetic Causes for Individual Differences.
2. Mise M, Hashizume T, Matsumoto S, Terauchi Y, Fujii T. Identification of non-functional allelic variant of CYP1A2 in dogs. *Pharmacogenetics* 2004. [PubMed](https://pubmed.ncbi.nlm.nih.gov/15564884/)
3. Tenmizu D ve ark. Identification of the novel canine CYP1A2 1117 C > T SNP causing protein deletion. 2004. [PubMed](https://pubmed.ncbi.nlm.nih.gov/15742977/)
4. Kamimura H. Genetic polymorphism of cytochrome P450s in beagles: possible influence of CYP1A2 deficiency on toxicological evaluations. *Arch Toxicol* 2006;80:732–738.
5. Gonzales Zamora F, Bigelow H, Yang H, Perez Jimenez T. Evaluation of the relationship between CYP1A2 gene copy number variation and CYP1A2 protein content and enzyme activity in canine liver. *Front Vet Sci* 2025;12:1511341.
6. ABD patenti US7399587B2: Canine CYP1A2 genetic polymorphism. [Google Patents](https://patents.google.com/patent/US7399587)
7. OMIA (Online Mendelian Inheritance in Animals), [OMIA:001405-9615](https://omia.org/OMIA001405/9615/).
8. PROSITE PS00086: Cytochrome P450 cysteine heme-iron ligand signature.
