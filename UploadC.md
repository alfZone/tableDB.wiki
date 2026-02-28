# Introdution

Manager the upload of files to a specific directory. It should support both POST and PUT methods for uploading, and also provide a way to list the uploaded files with their details (name, size, modification date). Additionally, it should have a method to generate HTML for displaying file previews based on their type (e.g., images, documents, etc.). The class should be flexible enough to allow configuration of the target upload directory and handle errors gracefully.

## Class constructer
__construct($targetDir) - Class constructer that initializes the target directory for uploads. If the directory does not exist, it creates it.
$targetDir is the full path on file system (e.g. /home/USER/public_html/FOLDER_FOR_UPLOAD

## Samples

´´´php
echo "teste";

$a= new UploadC();
$a->respondeProtocolo();

// Include CSS
echo $a->getFilePreviewCSS();

// Image (aviable for download usinig a click on the image)
echo $a->getFilePreviewHTML('https://exemplo.com/foto.jpg', [
    'width' => '300',
    'height' => '200',
    'class' => 'minha-imagem'
]);

// PDF with link to download
echo $a->getFilePreviewHTML('https://exemplo.com/documento.pdf', [
    'icon_size' => '48',
    'download_text' => 'Descarregar PDF'
]);

// Vídeo for download
echo $a->getFilePreviewHTML('https://exemplo.com/video.mp4', [
    'show_filename' => true,
    'target' => '_self' // Descarregar na mesma janela
]);

// Desable download button
echo getFilePreviewHTML('https://exemplo.com/arquivo.zip', [
    'show_download_button' => false,
    'icon_size' => '64'
]);

// Desable download attribute (opens instead of downloading)
echo $a->getFilePreviewHTML('https://exemplo.com/relatorio.pdf', [
    'download_attribute' => false,
    'target' => '_blank'
]);
´´´