# Prompt Gambar Per Shot

Pakai satu prompt mandiri untuk satu shot. Ganti bagian dalam kurung siku. Jangan mengganti ciri tokoh terkunci.

## Urutan prompt

1. Gaya flat 2D stickman.
2. Tokoh terkunci.
3. Aksi dan pose.
4. Ekspresi.
5. Latar pastel dan posisi benda tetap.
6. Komposisi dan rasio.
7. Negatif anti 3D.

## Rangka prompt bahasa Inggris

```text
Flat 2D stickman cartoon illustration. [locked character description]. Round white face with thick black outline, simple dot eyes, simple mouth, thin black line arms and legs, flat solid color clothes with simple cel shading. The character is [action and pose] with a [expression] expression and exaggerated cartoon motion lines. [pastel 2D background with fixed object positions]. Depth only from drawn perspective, overlapping flat shapes, and soft flat shadows. [vertical 9:16 or horizontal 16:9] composition, character clearly readable, clean thick outlines, bright flat colors. No 3D, no CGI, no volumetric model, no realistic texture, no photorealistic lighting, no Pixar style, no clay style, no live action.
```

## Contoh Shorts 9:16

```text
Flat 2D stickman cartoon illustration. Raka has a round white face with thick black outline, simple dot eyes, a blue flat shirt, brown pants, and a yellow cap. Thin black line arms and legs. Raka holds a large newspaper umbrella over a small orange cat with a green collar. Raka looks proud, the cat looks doubtful, cartoon rain lines fall around them. Pastel house porch background with a brown door on the left, a light blue window in the center, and a red flower pot on the right. Depth only from drawn perspective and flat shadows. Vertical 9:16 composition, clean thick outlines, bright flat colors. No 3D, no CGI, no volumetric model, no realistic texture, no photorealistic lighting, no Pixar style.
```

## Contoh long 16:9

```text
Flat 2D stickman cartoon illustration. Nara has a round white face with thick black outline, simple dot eyes, a green flat shirt, dark blue pants, and an orange scarf. Bimo has a round white face, a purple flat shirt, gray pants, and round black glasses. Nara points at a yellow cable trapped under a brown shed door while Bimo looks surprised. Pastel park background at dusk with a stone path in the center, a brown bench on the left, and a large tree on the right. Depth only from drawn perspective and flat shadows. Horizontal 16:9 composition, clean thick outlines, bright flat colors. No 3D, no CGI, no volumetric model, no realistic texture, no photorealistic lighting, no Pixar style.
```

## Prompt latar kosong

Buat latar kosong sebelum shot berisi tokoh.

```text
Empty flat 2D cartoon background, no characters. [location, wall color, floor color, door position, window position, fixed furniture positions]. Pastel colors, drawn perspective, overlapping flat shapes, soft flat shadows, clean thick outlines, clear empty space in the center for a stickman character. [vertical 9:16 or horizontal 16:9] composition. No 3D, no CGI, no volumetric furniture, no realistic texture, no photorealistic lighting.
```

## Bila hasil gagal

- Tokoh berubah: ulangi deskripsi tokoh terkunci persis dan kurangi tokoh tambahan.
- Latar berubah: sebutkan posisi benda tetap satu per satu.
- Terlihat 3D: tambahkan penekanan flat illustration, paper cutout look, no volume, no realistic shading.
- Teks rusak: jangan minta generator menggambar teks panjang. Tambahkan teks saat penyuntingan.
