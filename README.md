# cava
1. Glissez-déposez un fichier .mp3 depuis votre Chromebook directement dans la colonne de gauche (l'explorateur de fichiers) de votre Codespace. (Disons qu'il s'appelle musique.mp3).
2. Lancez la lecture en arrière-plan vers la carte virtuelle en ajoutant un & à la fin :bash
PULSE_SINK=virtuel mpg123 -q musique.mp3 &
3. Lancez cava immédiatement après :bash
cava
Les barres devraient maintenant réagir au rythme de votre fichier MP3 ! (Note : vous ne l'entendrez pas dans vos écouteurs, vous verrez uniquement l'animation visuelle. Pour quitter cava, appuyez sur q ou Ctrl + C).
