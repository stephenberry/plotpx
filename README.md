# PlotPx - High-Performance Rust Plotting Library

PlotPx is a high-performance Rust plotting library focused on fast pixel-based image generation.

## Core Modules

- **Magnitude plotting** - Direct pixel plotting with normalization
- **MagnitudeMapped** - Coordinate mapping and scaling
- **MagnitudeMappedGrid** - Grid layouts with shared scaling
- **Heatmap** - Density plotting with customizable stamps
- **Spectrum** - Frequency spectrum visualization with multiple styles
- **Color schemes** - Multiple built-in color gradients

## Example Output

Run `cargo test -- --nocapture` to regenerate the gallery in `docs/examples/`.

### Magnitude Gradient

![Magnitude gradient](docs/examples/magnitude.png)

```rust
use plotpx::{write_png, Magnitude};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const W: u32 = 512;
    const H: u32 = 512;

    let mut plot = Magnitude::new(W, H);

    for y in 0..H {
        for x in 0..W {
            let magnitude = (x + y) as f32 / (W + H) as f32;
            plot.add_point(x, y, magnitude);
        }
    }

    let image = plot.render();
    write_png("docs/examples/magnitude.png", &image, W, H)?;
    Ok(())
}
```

### Concentric Wave Magnitude

![Concentric wave magnitude](docs/examples/magnitude2.png)

```rust
use plotpx::{write_png, Magnitude};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const W: u32 = 512;
    const H: u32 = 512;

    let mut plot = Magnitude::new(W, H);
    let center_x = W as f32 / 2.0;
    let center_y = H as f32 / 2.0;
    let frequency = 20.0;

    for y in 0..H {
        for x in 0..W {
            let dx = x as f32 - center_x;
            let dy = y as f32 - center_y;
            let distance = (dx * dx + dy * dy).sqrt();
            let max_distance = (center_x * center_x + center_y * center_y).sqrt();
            let normalized_distance = distance / max_distance;
            let magnitude = ((normalized_distance * frequency).sin() + 1.0) / 2.0;
            plot.add_point(x, y, magnitude);
        }
    }

    let image = plot.render();
    write_png("docs/examples/magnitude2.png", &image, W, H)?;
    Ok(())
}
```

### Magnitude Mapped Surface

![Magnitude mapped surface](docs/examples/magnitude_mapped.png)

```rust
use plotpx::{write_png, MagnitudeMapped};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const W_DATA: u32 = 128;
    const H_DATA: u32 = 128;
    const W: u32 = 640;
    const H: u32 = 480;

    let mut plot = MagnitudeMapped::new(W_DATA, H_DATA, W, H);

    for y in 0..H_DATA {
        for x in 0..W_DATA {
            let magnitude = (x + y) as f32 / (W_DATA + H_DATA) as f32;
            plot.add_point(x, y, magnitude);
        }
    }

    let image = plot.render();
    write_png("docs/examples/magnitude_mapped.png", &image, W, H)?;
    Ok(())
}
```

### Magnitude Mapped Shrink

![Magnitude mapped shrink](docs/examples/magnitude_mapped_shrink.png)

```rust
use plotpx::{write_png, MagnitudeMapped};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const W_DATA: u32 = 512;
    const H_DATA: u32 = 512;
    const W: u32 = 256;
    const H: u32 = 256;

    let mut plot = MagnitudeMapped::new(W_DATA, H_DATA, W, H);

    for y in 0..H_DATA {
        for x in 0..W_DATA {
            let magnitude = (x + y) as f32 / (W_DATA + H_DATA) as f32;
            plot.add_point(x, y, magnitude);
        }
    }

    let image = plot.render();
    write_png("docs/examples/magnitude_mapped_shrink.png", &image, W, H)?;
    Ok(())
}
```

### Annotated Magnitude Chart

![Annotated magnitude chart](docs/examples/magnitude_annotated.png)

```rust
use plotpx::{
    write_png, AxisConfig, BorderColor, ChartAnnotations, ChartTitle, Magnitude,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const W: u32 = 1024;
    const H: u32 = 576;

    let mut plot = Magnitude::new(W, H);

    for y in 0..H {
        for x in 0..W {
            let fx = x as f32 / W as f32;
            let fy = y as f32 / H as f32;
            let magnitude =
                (fx * std::f32::consts::PI * 4.0).sin() * (fy * std::f32::consts::PI * 2.0).cos();
            plot.add_point(x, y, magnitude);
        }
    }

    let mut annotations = ChartAnnotations::default();
    annotations.border_color = BorderColor::White;
    annotations.title = Some(ChartTitle::new("Sine Wave Interference"));
    annotations.x_axis = Some(
        AxisConfig::new("Horizontal Position", 0.0, W as f32)
            .with_units("px")
            .with_tick_count(6)
            .with_decimal_places(0),
    );
    annotations.y_axis = Some(
        AxisConfig::new("Vertical Position", 0.0, H as f32)
            .with_units("px")
            .with_tick_count(5)
            .with_decimal_places(0),
    );

    let chart = plot.render_default_with_annotations(&annotations);
    write_png("docs/examples/magnitude_annotated.png", &chart.pixels, chart.width, chart.height)?;
    Ok(())
}
```

### Spiral Grid

![Spiral grid](docs/examples/spiral_grid.png)

```rust
use plotpx::{make_color_scheme, write_png, MagnitudeMapped, MagnitudeMappedGrid, Rgba};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const INPUT_SIZE: u32 = 200;
    const PLOT_SIZE: u32 = 150;
    const GRID_SIZE: usize = 4;

    let mut grid = MagnitudeMappedGrid::new(GRID_SIZE, INPUT_SIZE, INPUT_SIZE, PLOT_SIZE, PLOT_SIZE);

    for row in 0..GRID_SIZE {
        for col in 0..GRID_SIZE {
            let plot = grid.get_plot(row, col);
            let num_points = 150 + (row * 40) + (col * 30);
            let turns = 1.5 + (row as f32 * 0.4) + (col as f32 * 0.2);
            let spiral_points = generate_spiral(INPUT_SIZE, INPUT_SIZE, num_points, turns);
            plot_spiral(plot, &spiral_points, 1.0);
        }
    }

    let spiral_color_scheme: Vec<Rgba> = vec![
        [20, 0, 100, 255],
        [50, 0, 200, 255],
        [0, 100, 255, 255],
        [0, 200, 200, 255],
        [0, 255, 100, 255],
        [100, 255, 0, 255],
        [200, 255, 0, 255],
        [255, 200, 0, 255],
        [255, 100, 0, 255],
        [255, 0, 100, 255],
        [200, 0, 200, 255],
    ];

    let colors = make_color_scheme(&spiral_color_scheme, 128);
    let image = grid.render(&colors);
    write_png("docs/examples/spiral_grid.png", &image, PLOT_SIZE * GRID_SIZE as u32, PLOT_SIZE * GRID_SIZE as u32)?;
    Ok(())
}

fn generate_spiral(width: u32, height: u32, num_points: usize, turns: f32) -> Vec<(f32, f32)> {
    let mut data = Vec::with_capacity(num_points);
    let center_x = width as f32 / 2.0;
    let center_y = height as f32 / 2.0;
    let max_radius = width.min(height) as f32 / 2.0;

    for i in 0..num_points {
        let t = i as f32 / num_points as f32;
        let angle = turns * 2.0 * std::f32::consts::PI * t;
        let radius = max_radius * t;
        let x = center_x + radius * angle.cos();
        let y = center_y + radius * angle.sin();
        data.push((x, y));
    }

    data
}

fn plot_spiral(plot: &mut MagnitudeMapped, spiral_points: &[(f32, f32)], intensity: f32) {
    plot.reset();
    for &(x, y) in spiral_points {
        let x = x as u32;
        let y = y as u32;
        if x < plot.input_width && y < plot.input_height {
            plot.add_point(x, y, intensity);
        }
    }
}
```

### Heatmap

![Heatmap](docs/examples/heatmap.png)

```rust
use plotpx::{write_png, Heatmap};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const W: u32 = 512;
    const H: u32 = 512;
    const NPOINTS: usize = 600;

    let mut heatmap = Heatmap::new(W, H);
    let data = generate_spiral(W, H, NPOINTS, 10.0);

    for (x, y) in data {
        heatmap.add_point(x as u32, y as u32);
    }

    let image = heatmap.render();
    write_png("docs/examples/heatmap.png", &image, W, H)?;
    Ok(())
}

fn generate_spiral(width: u32, height: u32, num_points: usize, turns: f32) -> Vec<(f32, f32)> {
    let mut data = Vec::with_capacity(num_points);
    let center_x = width as f32 / 2.0;
    let center_y = height as f32 / 2.0;
    let max_radius = width.min(height) as f32 / 2.0;

    for i in 0..num_points {
        let t = i as f32 / num_points as f32;
        let angle = turns * 2.0 * std::f32::consts::PI * t;
        let radius = max_radius * t;
        let x = center_x + radius * angle.cos();
        let y = center_y + radius * angle.sin();
        data.push((x, y));
    }

    data
}
```

### Spectrum (Gradient Bars)

![Spectrum sine](docs/examples/spectrum_sine.png)

```rust
use plotpx::{write_png, BarStyle, Spectrum};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const BINS: u32 = 256;
    const W: u32 = 640;
    const H: u32 = 360;

    let mut plot = Spectrum::new(BINS, W, H);
    plot.style = BarStyle::Gradient;
    plot.show_peaks = true;
    plot.bar_width_factor = 0.8;

    let mut magnitudes = vec![0.0f32; BINS as usize];
    let peak_bin = 64;
    magnitudes[peak_bin] = 1.0;

    for i in 1..=10 {
        if peak_bin >= i {
            magnitudes[peak_bin - i] = 1.0 / (i * i) as f32;
        }
        if peak_bin + i < BINS as usize {
            magnitudes[peak_bin + i] = 1.0 / (i * i) as f32;
        }
    }

    plot.update(&magnitudes);
    let image = plot.render();
    write_png("docs/examples/spectrum_sine.png", &image, W, H)?;
    Ok(())
}
```

### Spectrum (Inferno)

![Spectrum complex](docs/examples/spectrum_complex.png)

```rust
use plotpx::{make_color_scheme, write_png, BarStyle, Spectrum, INFERNO_KEY_COLORS};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    const BINS: u32 = 256;
    const W: u32 = 640;
    const H: u32 = 360;

    let mut plot = Spectrum::new(BINS, W, H);
    plot.style = BarStyle::Solid;
    plot.show_peaks = true;
    plot.bar_width_factor = 0.9;

    let mut magnitudes = vec![0.0f32; BINS as usize];
    let peaks = [32usize, 64, 96, 128, 192];
    let amplitudes = [0.5f32, 1.0, 0.7, 0.3, 0.8];

    for (idx, &peak_bin) in peaks.iter().enumerate() {
        let amplitude = amplitudes[idx];
        magnitudes[peak_bin] = amplitude;

        for i in 1..=5 {
            if peak_bin >= i {
                magnitudes[peak_bin - i] = amplitude / (i * i) as f32;
            }
            if peak_bin + i < BINS as usize {
                magnitudes[peak_bin + i] = amplitude / (i * i) as f32;
            }
        }
    }

    plot.update(&magnitudes);
    let image = plot.render_with_colors(&make_color_scheme(INFERNO_KEY_COLORS, 128));
    write_png("docs/examples/spectrum_complex.png", &image, W, H)?;
    Ok(())
}
```

## Building and Running

```bash
cargo build --release
```

## Dependencies

- `png` - PNG encoding/decoding
- `num-complex` - Complex number support

# Julia Integration

PlotPx ships a shared library (`cdylib`) together with a Julia module that wraps the FFI. This lets you drive the renderer from Julia and receive PNG bytes or save them straight to disk.

The Julia package looks for prebuilt binaries published as GitHub release artifacts first. When a matching artifact is present, `Pkg.Artifacts` downloads it automatically; otherwise the wrapper falls back to the crate's local `target/release` output, so building from source still works for development builds.

### Prerequisites

- Instantiate the Julia project to download the prebuilt `libplotpx` artifact (the helper installs the Rust shared library automatically):
  ```bash
  julia --project=julia/PlotPx -e 'using Pkg; Pkg.instantiate()'
  ```
- (Optional) Run the Julia package tests end-to-end:
  ```bash
  JULIA_DEPOT_PATH=$(mktemp -d) julia --project=julia/PlotPx julia/PlotPx/test/runtests.jl
  ```

If you're working on the Rust sources and want the Julia helper to use a local build instead, run `cargo build --release`; the wrapper detects `target/release/libplotpx.*` automatically.

### Using the helper module from Julia

```julia
using Pkg
Pkg.activate("julia/PlotPx")
Pkg.instantiate() # downloads the libplotpx artifact and dependencies
using PlotPx

data = [Float32(x + y) for y in 0:255, x in 0:255]

# Receive PNG bytes in-memory
png = PlotPx.write_png_bytes(data)

# Or write the PNG to disk (returns the provided path)
PlotPx.write_png_file("plot.png", data; saturation=10.0)

# Custom RGBA gradient (two stops)
colors = UInt8[0, 0, 0, 255, 255, 255, 255, 255]
png_custom = PlotPx.write_png_bytes(:magnitude, data; colors=colors, saturation=5.0)

# Alternate plot styles
heat_points = [(10, 12), (64, 32, 0.5f0)]
heat_png = PlotPx.write_png_bytes(:heatmap, heat_points; width=128, height=96)

spectrum = Float32.(1:64) ./ 64
spec_png = PlotPx.write_png_bytes(
    :spectrum,
    spectrum;
    width=512,
    height=256,
    style=:gradient,
    show_peaks=true,
    peak_decay=0.05,
)

Pkg.deactivate()
```

API highlights:

| Call | Use it for | Notes |
| --- | --- | --- |
| `write_png_bytes(data; kwargs...)` | Quick magnitude plots returned as PNG bytes. | Treats matrix inputs as `:magnitude` and infers width/height automatically. |
| `write_png_bytes(plot::Symbol, data; kwargs...)` | Switching between `:magnitude`, `:magnitude_mapped`, `:heatmap`, or `:spectrum`. | Supply the plot-specific keywords (`image_width`/`image_height` for mapped plots, `width`/`height` for heatmaps, spectrum styling options, etc.). |
| `write_png_file(path, plot::Symbol, data; kwargs...)` | Writing the rendered output straight to disk. | Mirrors the symbol-based API and returns the written path; omit the symbol to default to `:magnitude`. |

> Both functions accept optional `saturation` (positive real) to clamp magnitude ranges and optional `colors` (multiples of 4 `UInt8` RGBA bytes). Errors from the Rust side surface as Julia exceptions with descriptive messages.
