<?php
session_start();
?>

<!DOCTYPE html>
<html>
<head>
    <title>Image Upload</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

<div class="container">
    <h2>Upload Image</h2>

    <form action="upload.php" method="POST" enctype="multipart/form-data">
        <input type="file" name="image" required>
        <br><br>
        <button type="submit" name="submit">Upload Image</button>
    </form>

    <?php
    if(isset($_SESSION['msg'])){
        echo "<p class='msg'>" . $_SESSION['msg'] . "</p>";
        unset($_SESSION['msg']);
    }
    ?>

    <br>
    <a href="gallery.php" class="btn">View Gallery</a>
</div>

</body>
</html>

<?php
session_start();

$targetDir = "uploads/";
$file = $_FILES['image'];

$fileName = time() . "_" . basename($file["name"]);
$targetFilePath = $targetDir . $fileName;

$fileType = strtolower(pathinfo($targetFilePath, PATHINFO_EXTENSION));

$allowedTypes = array("jpg","jpeg","png","gif");
$maxSize = 2 * 1024 * 1024; // 2MB

// Check file selected
if(empty($file["name"])){
    $_SESSION['msg'] = "❌ Please select an image!";
    header("Location: index.php");
    exit();
}

// Validate type
if(!in_array($fileType, $allowedTypes)){
    $_SESSION['msg'] = "❌ Only JPG, JPEG, PNG, GIF allowed!";
    header("Location: index.php");
    exit();
}

// Validate size
if($file["size"] > $maxSize){
    $_SESSION['msg'] = "❌ File size must be less than 2MB!";
    header("Location: index.php");
    exit();
}

// Validate upload error
if($file["error"] !== 0){
    $_SESSION['msg'] = "❌ Upload error occurred!";
    header("Location: index.php");
    exit();
}

// Move file
if(move_uploaded_file($file["tmp_name"], $targetFilePath)){

    // Save upload history in session
    $_SESSION['uploads'][] = $fileName;

    $_SESSION['msg'] = "✅ Image uploaded successfully!";
} else {
    $_SESSION['msg'] = "❌ Failed to upload image!";
}

header("Location: index.php");
?>

<?php
session_start();
$images = glob("uploads/*.*");
?>

<!DOCTYPE html>
<html>
<head>
    <title>Gallery</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

<div class="container">
    <h2>🖼️ Image Gallery</h2>

    <div class="gallery">
        <?php
        if(count($images) > 0){
            foreach($images as $img){
                echo "<div class='box'>";
                echo "<img src='$img'>";
                echo "</div>";
            }
        } else {
            echo "<p>No images uploaded yet.</p>";
        }
        ?>
    </div>

    <br>
    <a href="index.php" class="btn">⬅ Upload More</a>
</div>

</body>
</html>

