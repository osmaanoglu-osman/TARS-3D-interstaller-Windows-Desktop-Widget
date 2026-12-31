# Tars
try {
    Add-Type -AssemblyName PresentationFramework
    Add-Type -AssemblyName PresentationCore
    Add-Type -AssemblyName WindowsBase

    # Hide console window automatically so no MS-DOS window stays open
    Add-Type -Name ConsoleHelper -Namespace Win32 -MemberDefinition '
        [DllImport("kernel32.dll")] public static extern IntPtr GetConsoleWindow();
        [DllImport("user32.dll")] public static extern bool ShowWindow(IntPtr hWnd, int nCmdShow);
    '
    $consolePtr = [Win32.ConsoleHelper]::GetConsoleWindow()
    if ($consolePtr -ne [IntPtr]::Zero) { [Win32.ConsoleHelper]::ShowWindow($consolePtr, 0) | Out-Null }

    [xml]$xaml = @"
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="TARS 3D"
        Width="270" Height="340"
        WindowStyle="None"
        AllowsTransparency="True"
        Background="Transparent"
        Topmost="True"
        ShowInTaskbar="False"
        ResizeMode="NoResize">
    <Grid Background="Transparent">
        <Viewport3D x:Name="Viewport" IsHitTestVisible="True">
            <Viewport3D.Camera>
                <PerspectiveCamera Position="-3.6, 1.1, 8.4"
                                   LookDirection="3.6, -1.0, -8.4"
                                   UpDirection="0, 1, 0"
                                   FieldOfView="35"/>
            </Viewport3D.Camera>
            <ModelVisual3D>
                <ModelVisual3D.Content>
                    <Model3DGroup x:Name="WorldGroup">
                        <AmbientLight Color="#68707A"/>
                        <DirectionalLight Color="#FFF7ED" Direction="0.45, -0.65, -0.9"/>
                        <DirectionalLight Color="#7898B8" Direction="-0.85, 0.25, -0.45"/>
                    </Model3DGroup>
                </ModelVisual3D.Content>
            </ModelVisual3D>
        </Viewport3D>

        <!-- Sci-fi quote bubble (hidden by default) -->
        <Border x:Name="QuoteBox" VerticalAlignment="Top" HorizontalAlignment="Center"
                Margin="10,6,10,0" MaxWidth="240"
                Background="#DD0D1218" BorderBrush="#AAFF9E2C" BorderThickness="1.2"
                CornerRadius="6" Padding="8,5" Visibility="Collapsed">
            <TextBlock x:Name="QuoteText" Text="Mizah ayari: %75."
                       Foreground="#FFFFE8B5" FontFamily="Consolas" FontSize="11"
                       TextWrapping="Wrap" TextAlignment="Center"/>
        </Border>
    </Grid>
</Window>
"@

    $reader = New-Object System.Xml.XmlNodeReader $xaml
    $window = [Windows.Markup.XamlReader]::Load($reader)

    $worldGroup = $window.FindName("WorldGroup")
    $quoteBox   = $window.FindName("QuoteBox")
    $quoteText  = $window.FindName("QuoteText")

    # Helper: Front face quad with exact UV coordinates for crisp vector textures
    function New-FrontFaceMesh([double]$cx, [double]$cy, [double]$cz, [double]$w, [double]$h, [double]$d) {
        $mesh = New-Object System.Windows.Media.Media3D.MeshGeometry3D
        $x0 = $cx - $w/2; $x1 = $cx + $w/2
        $y0 = $cy - $h/2; $y1 = $cy + $h/2
        $z1 = $cz + $d/2

        $mesh.Positions.Add((New-Object System.Windows.Media.Media3D.Point3D($x0, $y0, $z1)))
        $mesh.Positions.Add((New-Object System.Windows.Media.Media3D.Point3D($x1, $y0, $z1)))
        $mesh.Positions.Add((New-Object System.Windows.Media.Media3D.Point3D($x1, $y1, $z1)))
        $mesh.Positions.Add((New-Object System.Windows.Media.Media3D.Point3D($x0, $y1, $z1)))

        $mesh.TextureCoordinates.Add((New-Object System.Windows.Point(0, 1)))
        $mesh.TextureCoordinates.Add((New-Object System.Windows.Point(1, 1)))
        $mesh.TextureCoordinates.Add((New-Object System.Windows.Point(1, 0)))
        $mesh.TextureCoordinates.Add((New-Object System.Windows.Point(0, 0)))

        $mesh.TriangleIndices.Add(0); $mesh.TriangleIndices.Add(1); $mesh.TriangleIndices.Add(2)
        $mesh.TriangleIndices.Add(0); $mesh.TriangleIndices.Add(2); $mesh.TriangleIndices.Add(3)
        return $mesh
    }

    # Helper: Back, Left, Right, Top, Bottom faces of the 3D slab
    function New-BodySidesMesh([double]$cx, [double]$cy, [double]$cz, [double]$w, [double]$h, [double]$d) {
        $mesh = New-Object System.Windows.Media.Media3D.MeshGeometry3D
        $x0 = $cx - $w/2; $x1 = $cx + $w/2
        $y0 = $cy - $h/2; $y1 = $cy + $h/2
        $z0 = $cz - $d/2; $z1 = $cz + $d/2

        $faces = @(
            # Back (-Z)
            @(@($x1,$y0,$z0), @($x0,$y0,$z0), @($x0,$y1,$z0), @($x1,$y1,$z0)),
            # Left (-X)
            @(@($x0,$y0,$z0), @($x0,$y0,$z1), @($x0,$y1,$z1), @($x0,$y1,$z0)),
            # Right (+X)
            @(@($x1,$y0,$z1), @($x1,$y0,$z0), @($x1,$y1,$z0), @($x1,$y1,$z1)),
            # Top (+Y)
            @(@($x0,$y1,$z1), @($x1,$y1,$z1), @($x1,$y1,$z0), @($x0,$y1,$z0)),
            # Bottom (-Y)
            @(@($x0,$y0,$z0), @($x1,$y0,$z0), @($x1,$y0,$z1), @($x0,$y0,$z1))
        )

        $idx = 0
        foreach ($f in $faces) {
            foreach ($pt in $f) {
                $mesh.Positions.Add((New-Object System.Windows.Media.Media3D.Point3D($pt[0], $pt[1], $pt[2])))
            }
            $mesh.TriangleIndices.Add($idx); $mesh.TriangleIndices.Add($idx + 1); $mesh.TriangleIndices.Add($idx + 2)
            $mesh.TriangleIndices.Add($idx); $mesh.TriangleIndices.Add($idx + 2); $mesh.TriangleIndices.Add($idx + 3)
            $idx += 4
        }
        return $mesh
    }

    function New-MetalMaterial([string]$hexColor, [double]$specPower = 55) {
        $grp = New-Object System.Windows.Media.Media3D.MaterialGroup
        $brush = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.ColorConverter]::ConvertFromString($hexColor))
        $grp.Children.Add((New-Object System.Windows.Media.Media3D.DiffuseMaterial $brush))
        $specBrush = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.Color]::FromArgb(165, 235, 242, 250))
        $grp.Children.Add((New-Object System.Windows.Media.Media3D.SpecularMaterial($specBrush, $specPower)))
        return $grp
    }

    # Build authentic brushed-metal VisualBrush textures matching the TARS reference images
    function New-SlabFrontMaterial([string]$kind) {
        $canvas = New-Object System.Windows.Controls.Canvas
        $canvas.Width = 100
        $canvas.Height = 600

        # Brushed steel vertical gradient background
        $bg = New-Object System.Windows.Media.LinearGradientBrush
        $bg.StartPoint = New-Object System.Windows.Point(0, 0)
        $bg.EndPoint   = New-Object System.Windows.Point(1, 0.08)
        if ($kind -eq "outer") {
            $bg.GradientStops.Add((New-Object System.Windows.Media.GradientStop([System.Windows.Media.ColorConverter]::ConvertFromString("#9BA2AA"), 0.0)))
            $bg.GradientStops.Add((New-Object System.Windows.Media.GradientStop([System.Windows.Media.ColorConverter]::ConvertFromString("#7F8790"), 0.5)))
            $bg.GradientStops.Add((New-Object System.Windows.Media.GradientStop([System.Windows.Media.ColorConverter]::ConvertFromString("#6A727B"), 1.0)))
        } else {
            $bg.GradientStops.Add((New-Object System.Windows.Media.GradientStop([System.Windows.Media.ColorConverter]::ConvertFromString("#A8AFB8"), 0.0)))
            $bg.GradientStops.Add((New-Object System.Windows.Media.GradientStop([System.Windows.Media.ColorConverter]::ConvertFromString("#8C949E"), 0.5)))
            $bg.GradientStops.Add((New-Object System.Windows.Media.GradientStop([System.Windows.Media.ColorConverter]::ConvertFromString("#757D87"), 1.0)))
        }
        $canvas.Background = $bg

        $seamBrush = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.ColorConverter]::ConvertFromString("#262B31"))
        $hiBrush   = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.Color]::FromArgb(55, 255, 255, 255))

        # Helper to draw a horizontal seam
        $addHSeam = {
            param([double]$y, [double]$thick = 2.5)
            $r = New-Object System.Windows.Shapes.Rectangle
            $r.Width = 100; $r.Height = $thick; $r.Fill = $seamBrush
            [System.Windows.Controls.Canvas]::SetLeft($r, 0)
            [System.Windows.Controls.Canvas]::SetTop($r, $y)
            $canvas.Children.Add($r) | Out-Null

            $h = New-Object System.Windows.Shapes.Rectangle
            $h.Width = 100; $h.Height = 1.2; $h.Fill = $hiBrush
            [System.Windows.Controls.Canvas]::SetLeft($h, 0)
            [System.Windows.Controls.Canvas]::SetTop($h, $y + $thick)
            $canvas.Children.Add($h) | Out-Null
        }

        # Helper to draw a vertical seam
        $addVSeam = {
            param([double]$x, [double]$y1 = 0, [double]$y2 = 600)
            $r = New-Object System.Windows.Shapes.Rectangle
            $r.Width = 2.0; $r.Height = ($y2 - $y1); $r.Fill = $seamBrush
            [System.Windows.Controls.Canvas]::SetLeft($r, $x)
            [System.Windows.Controls.Canvas]::SetTop($r, $y1)
            $canvas.Children.Add($r) | Out-Null
        }

        if ($kind -eq "outer") {
            # Modular segmented outer leg grid (just like the reference photos)
            & $addVSeam 33 0 600
            & $addVSeam 66 0 600
            foreach ($y in @(45, 90, 135, 195, 295, 395, 455, 505, 552)) {
                & $addHSeam $y 2.4
            }
        }
        else {
            # Inner slabs (Slab 2 & Slab 3): center vertical seam
            & $addVSeam 49 0 600

            # Upper black display band (wraps across both inner slabs)
            $topBand = New-Object System.Windows.Shapes.Rectangle
            $topBand.Width = 100; $topBand.Height = 82
            $topBand.Fill = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.ColorConverter]::ConvertFromString("#121519"))
            [System.Windows.Controls.Canvas]::SetLeft($topBand, 0)
            [System.Windows.Controls.Canvas]::SetTop($topBand, 88)
            $canvas.Children.Add($topBand) | Out-Null

            # Subtle telemetry text on the black screen
            $tele = New-Object System.Windows.Controls.TextBlock
            $tele.Text = if ($kind -eq "innerLeft") { "SYS OK`nHUMOR 75%`nHONEST 90%" } else { "ORBIT SYNC`nGARGANTUA`nENDURANCE" }
            $tele.Foreground = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.Color]::FromArgb(170, 165, 215, 245))
            $tele.FontFamily = New-Object System.Windows.Media.FontFamily("Consolas")
            $tele.FontSize = 11
            [System.Windows.Controls.Canvas]::SetLeft($tele, 10)
            [System.Windows.Controls.Canvas]::SetTop($tele, 104)
            $canvas.Children.Add($tele) | Out-Null

            # Lower black band (wraps across both inner slabs)
            $botBand = New-Object System.Windows.Shapes.Rectangle
            $botBand.Width = 100; $botBand.Height = 76
            $botBand.Fill = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.ColorConverter]::ConvertFromString("#121519"))
            [System.Windows.Controls.Canvas]::SetLeft($botBand, 0)
            [System.Windows.Controls.Canvas]::SetTop($botBand, 434)
            $canvas.Children.Add($botBand) | Out-Null

            # Horizontal panel seams
            foreach ($y in @(88, 170, 295, 434, 510)) {
                & $addHSeam $y 2.6
            }

            if ($kind -eq "innerLeft") {
                # ICONIC VERTICAL GOLDEN-ORANGE "TARS" TEXT (bottom-to-top, left half)
                $tarsTxt = New-Object System.Windows.Controls.TextBlock
                $tarsTxt.Text = "TARS"
                $tarsTxt.Foreground = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.ColorConverter]::ConvertFromString("#F59E2D"))
                $tarsTxt.FontFamily = New-Object System.Windows.Media.FontFamily("Segoe UI")
                $tarsTxt.FontWeight = [System.Windows.FontWeights]::Bold
                $tarsTxt.FontSize = 36
                $tarsTxt.RenderTransform = New-Object System.Windows.Media.RotateTransform(-90)
                [System.Windows.Controls.Canvas]::SetLeft($tarsTxt, 4)
                [System.Windows.Controls.Canvas]::SetTop($tarsTxt, 282)
                $canvas.Children.Add($tarsTxt) | Out-Null

                # ICONIC GOLDEN-ORANGE BRAILLE DOTS (right half, next to TARS)
                $dotBrush = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.ColorConverter]::ConvertFromString("#F59E2D"))
                $brailleCoords = @(
                    @(64,190), @(78,190), @(64,203),
                    @(78,218), @(64,231), @(78,231),
                    @(64,248), @(64,261), @(78,261),
                    @(64,274), @(78,274)
                )
                foreach ($pt in $brailleCoords) {
                    $dot = New-Object System.Windows.Shapes.Ellipse
                    $dot.Width = 7.5; $dot.Height = 7.5; $dot.Fill = $dotBrush
                    [System.Windows.Controls.Canvas]::SetLeft($dot, $pt[0])
                    [System.Windows.Controls.Canvas]::SetTop($dot, $pt[1])
                    $canvas.Children.Add($dot) | Out-Null
                }
            }
        }

        $vb = New-Object System.Windows.Media.VisualBrush $canvas
        $vb.Stretch = [System.Windows.Media.Stretch]::Fill

        $grp = New-Object System.Windows.Media.Media3D.MaterialGroup
        $grp.Children.Add((New-Object System.Windows.Media.Media3D.DiffuseMaterial $vb))
        $specBrush = New-Object System.Windows.Media.SolidColorBrush ([System.Windows.Media.Color]::FromArgb(145, 240, 246, 255))
        $grp.Children.Add((New-Object System.Windows.Media.Media3D.SpecularMaterial($specBrush, 52)))
        return $grp
    }

    $sideOuterMat = New-MetalMaterial "#6E7680" 50
    $sideInnerMat = New-MetalMaterial "#7C848F" 55

    # Master TARS 3D group
    $tarsGroup = New-Object System.Windows.Media.Media3D.Model3DGroup
    $bodyYaw   = New-Object System.Windows.Media.Media3D.AxisAngleRotation3D((New-Object System.Windows.Media.Media3D.Vector3D(0,1,0)), 0)
    $bodyTrans = New-Object System.Windows.Media.Media3D.TranslateTransform3D(0, 0, 0)
    $tarsXf    = New-Object System.Windows.Media.Media3D.Transform3DGroup
    $tarsXf.Children.Add((New-Object System.Windows.Media.Media3D.RotateTransform3D $bodyYaw))
    $tarsXf.Children.Add($bodyTrans)
    $tarsGroup.Transform = $tarsXf

    function New-Slab([double]$xPos, [string]$kind, $sideMat) {
        $g = New-Object System.Windows.Media.Media3D.Model3DGroup

        $w = 0.45; $h = 4.25; $d = 0.48
        $frontMat = New-SlabFrontMaterial $kind

        $frontModel = New-Object System.Windows.Media.Media3D.GeometryModel3D((New-FrontFaceMesh $xPos 0 0 $w $h $d), $frontMat)
        $sidesModel = New-Object System.Windows.Media.Media3D.GeometryModel3D((New-BodySidesMesh $xPos 0 0 $w $h $d), $sideMat)

        $g.Children.Add($frontModel)
        $g.Children.Add($sidesModel)

        $rot = New-Object System.Windows.Media.Media3D.AxisAngleRotation3D((New-Object System.Windows.Media.Media3D.Vector3D(1,0,0)), 0)
        $g.Transform = New-Object System.Windows.Media.Media3D.RotateTransform3D $rot
        return [PSCustomObject]@{ Group = $g; Rot = $rot }
    }

    $slab1 = New-Slab -0.73 "outer"     $sideOuterMat
    $slab2 = New-Slab -0.24 "innerLeft" $sideInnerMat
    $slab3 = New-Slab  0.24 "innerRight" $sideInnerMat
    $slab4 = New-Slab  0.73 "outer"     $sideOuterMat

    $tarsGroup.Children.Add($slab1.Group)
    $tarsGroup.Children.Add($slab2.Group)
    $tarsGroup.Children.Add($slab3.Group)
    $tarsGroup.Children.Add($slab4.Group)
    $worldGroup.Children.Add($tarsGroup)

    # Quotes
    $quotes = @(
        "Mizah ayari: %75.",
        "Durustluk ayari: %90.",
        "Cooper, bu imkansiz degil... gerekli.",
        "Kendi kendini imha: 10... saka.",
        "S.T.A.Y.",
        "Gargantua'ya fazla yaklasma.",
        "Yildiz moduna gecmeye hazir misin?"
    )
    $script:rand = New-Object System.Random
    $script:quoteTicks = 0

    $showQuote = {
        $quoteText.Text = $quotes[$script:rand.Next($quotes.Count)]
        $quoteBox.Visibility = [System.Windows.Visibility]::Visible
        $script:quoteTicks = 150
    }

    $script:mode = "walk"
    $script:speedMult = 0.55
    $script:isPaused = $false

    # Context Menu
    $ctx = New-Object System.Windows.Controls.ContextMenu

    $menuWalk = New-Object System.Windows.Controls.MenuItem
    $menuWalk.Header = "Yurume Modu (Klasik TARS)"
    $menuWalk.Add_Click({ $script:mode = "walk" })

    $menuWheel = New-Object System.Windows.Controls.MenuItem
    $menuWheel.Header = "Yildiz / Tekerlek Modu"
    $menuWheel.Add_Click({ $script:mode = "wheel" })

    $menuIdle = New-Object System.Windows.Controls.MenuItem
    $menuIdle.Header = "Bekleme Modu"
    $menuIdle.Add_Click({ $script:mode = "idle" })

    # Speed submenu (Yavas / Orta / Hizli)
    $menuSpeed = New-Object System.Windows.Controls.MenuItem
    $menuSpeed.Header = "Hareket Hizi"

    $menuSlow = New-Object System.Windows.Controls.MenuItem
    $menuSlow.Header = "Yavas"
    $menuSlow.IsCheckable = $true
    $menuSlow.IsChecked = $true

    $menuNormal = New-Object System.Windows.Controls.MenuItem
    $menuNormal.Header = "Orta"
    $menuNormal.IsCheckable = $true

    $menuFast = New-Object System.Windows.Controls.MenuItem
    $menuFast.Header = "Hizli"
    $menuFast.IsCheckable = $true

    $menuSlow.Add_Click({
        $script:speedMult = 0.55
        $menuSlow.IsChecked = $true; $menuNormal.IsChecked = $false; $menuFast.IsChecked = $false
    })
    $menuNormal.Add_Click({
        $script:speedMult = 1.0
        $menuSlow.IsChecked = $false; $menuNormal.IsChecked = $true; $menuFast.IsChecked = $false
    })
    $menuFast.Add_Click({
        $script:speedMult = 1.7
        $menuSlow.IsChecked = $false; $menuNormal.IsChecked = $false; $menuFast.IsChecked = $true
    })

    $menuSpeed.Items.Add($menuSlow)   | Out-Null
    $menuSpeed.Items.Add($menuNormal) | Out-Null
    $menuSpeed.Items.Add($menuFast)   | Out-Null

    $menuQuote = New-Object System.Windows.Controls.MenuItem
    $menuQuote.Header = "Replik Soyle"
    $menuQuote.Add_Click($showQuote)

    $menuTopmost = New-Object System.Windows.Controls.MenuItem
    $menuTopmost.Header = "Her Zaman Ustte"
    $menuTopmost.IsCheckable = $true
    $menuTopmost.IsChecked = $true
    $menuTopmost.Add_Click({ $window.Topmost = $menuTopmost.IsChecked })

    $menuPause = New-Object System.Windows.Controls.MenuItem
    $menuPause.Header = "Duraklat / Devam Et"
    $menuPause.Add_Click({ $script:isPaused = -not $script:isPaused })

    $menuSmall = New-Object System.Windows.Controls.MenuItem
    $menuSmall.Header = "Kucuk Boyut"
    $menuSmall.Add_Click({ $window.Width = 175; $window.Height = 220 })

    $menuMedium = New-Object System.Windows.Controls.MenuItem
    $menuMedium.Header = "Orta Boyut"
    $menuMedium.Add_Click({ $window.Width = 270; $window.Height = 340 })

    $menuLarge = New-Object System.Windows.Controls.MenuItem
    $menuLarge.Header = "Buyuk Boyut"
    $menuLarge.Add_Click({ $window.Width = 380; $window.Height = 478 })

    $menuExit = New-Object System.Windows.Controls.MenuItem
    $menuExit.Header = "Kapat"
    $menuExit.Add_Click({ $window.Close() })

    $ctx.Items.Add($menuWalk)    | Out-Null
    $ctx.Items.Add($menuWheel)   | Out-Null
    $ctx.Items.Add($menuIdle)    | Out-Null
    $ctx.Items.Add($menuSpeed)   | Out-Null
    $ctx.Items.Add((New-Object System.Windows.Controls.Separator)) | Out-Null
    $ctx.Items.Add($menuQuote)   | Out-Null
    $ctx.Items.Add($menuTopmost) | Out-Null
    $ctx.Items.Add($menuPause)   | Out-Null
    $ctx.Items.Add((New-Object System.Windows.Controls.Separator)) | Out-Null
    $ctx.Items.Add($menuSmall)   | Out-Null
    $ctx.Items.Add($menuMedium)  | Out-Null
    $ctx.Items.Add($menuLarge)   | Out-Null
    $ctx.Items.Add((New-Object System.Windows.Controls.Separator)) | Out-Null
    $ctx.Items.Add($menuExit)    | Out-Null
    $window.ContextMenu = $ctx

    $workArea = [System.Windows.SystemParameters]::WorkArea
    $window.Left = $workArea.Right - $window.Width - 380
    $window.Top  = $workArea.Bottom - $window.Height - 25

    $window.Add_MouseLeftButtonDown({
        if ($_.ClickCount -eq 2) {
            & $showQuote
        } elseif ($_.ButtonState -eq [System.Windows.Input.MouseButtonState]::Pressed) {
            $window.DragMove()
        }
    })

    $window.Add_MouseWheel({
        $delta = if ($_.Delta -gt 0) { 1.08 } else { 0.92 }
        $newW = [Math]::Max(130, [Math]::Min(520, $window.Width * $delta))
        $newH = $newW * 1.26
        $window.Width  = $newW
        $window.Height = $newH
    })

    $script:t = 0.0
    $timer = New-Object System.Windows.Threading.DispatcherTimer
    $timer.Interval = [TimeSpan]::FromMilliseconds(22)

    $timer.Add_Tick({
        if ($script:quoteTicks -gt 0) {
            $script:quoteTicks--
            if ($script:quoteTicks -eq 0) {
                $quoteBox.Visibility = [System.Windows.Visibility]::Collapsed
            }
        }

        if ($script:isPaused) { return }

        if ($script:mode -eq "walk") {
            $script:t += 0.055 * $script:speedMult
            $outerAngle = [Math]::Sin($script:t) * 28.0
            $innerAngle = -[Math]::Sin($script:t) * 18.0

            $slab1.Rot.Angle = $outerAngle
            $slab4.Rot.Angle = $outerAngle
            $slab2.Rot.Angle = $innerAngle
            $slab3.Rot.Angle = $innerAngle

            $bodyTrans.OffsetY = [Math]::Abs([Math]::Sin($script:t)) * 0.24
            $bodyYaw.Angle = [Math]::Sin($script:t * 0.5) * 6.0
        }
        elseif ($script:mode -eq "wheel") {
            $script:t += 0.14 * $script:speedMult
            $base = ($script:t * 55.0) % 360
            $slab1.Rot.Angle = $base
            $slab2.Rot.Angle = ($base + 45) % 360
            $slab3.Rot.Angle = ($base + 90) % 360
            $slab4.Rot.Angle = ($base + 135) % 360
            $bodyTrans.OffsetY = [Math]::Sin($script:t * 2) * 0.08
            $bodyYaw.Angle = 0
        }
        else {
            $script:t += 0.03 * $script:speedMult
            $slab1.Rot.Angle = [Math]::Sin($script:t) * 4.0
            $slab4.Rot.Angle = -[Math]::Sin($script:t) * 4.0
            $slab2.Rot.Angle = 0
            $slab3.Rot.Angle = 0
            $bodyTrans.OffsetY = [Math]::Sin($script:t) * 0.05
            $bodyYaw.Angle = [Math]::Sin($script:t * 0.6) * 8.0
        }
    })

    $timer.Start()
    $window.ShowDialog() | Out-Null
}
catch {
    Add-Type -AssemblyName PresentationFramework
    [System.Windows.MessageBox]::Show($_.Exception.ToString(), "TARS 3D Hata")
}
