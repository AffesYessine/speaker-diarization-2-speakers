# Diarisation audio à deux locuteurs

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

## 🇫🇷 Français

Pipeline de **diarisation** (« qui parle quand ? ») pour des enregistrements à **deux locuteurs**, comme un appel téléphonique ou un entretien.

### Étapes du pipeline

1. **Débruitage** : Demucs (deep learning) ou noisereduce (spectral gating).
2. **Détection de la parole** : Silero VAD v5, avec fenêtre glissante et seuils adaptatifs.
3. **Empreintes vocales** : ECAPA-TDNN (SpeechBrain), avec Resemblyzer en option.
4. **Regroupement** des segments par locuteur : HDBSCAN, avec repli sur un clustering agglomératif.
5. **Post-traitement** : fusion des segments proches, lissage, nettoyage.
6. **Visualisation** : frise chronologique des tours de parole.

### Lancer le projet

- Ouvrez `notebooks/speaker_diarization_pipeline.ipynb` dans Google Colab (GPU recommandé).
- Indiquez le chemin de **votre propre fichier audio** dans la configuration (`audio_path`). Aucun enregistrement n'est fourni.

### Technologies

Python · PyTorch · torchaudio · SpeechBrain · Silero VAD · Demucs · noisereduce · HDBSCAN · scikit-learn · librosa · Matplotlib

---

## 🇬🇧 English

**Speaker diarization** ("who spoke when?") pipeline for **two-speaker** recordings such as phone calls: denoising (Demucs or noisereduce) → Silero VAD v5 → ECAPA-TDNN speaker embeddings (SpeechBrain) → HDBSCAN clustering with agglomerative fallback → segment merging and smoothing → speaker timeline. Set `audio_path` to your own recording; no audio is included.

---

**Auteur / Author:** Yessine AFFES — [LinkedIn](https://www.linkedin.com/in/yassine-affes/)
