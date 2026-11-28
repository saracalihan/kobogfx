# kobogfx

A small raylib-style 2D drawing and touch library for the Kobo e-reader (tested on the Clara Colour). It draws straight into the framebuffer, so no X, no Nickel and no cgo are needed.

**The same code runs on the Kobo and in the [kobo-emu](https://github.com/saracalihan/ereader-screen-simulator) emulator**; the only difference is the path passed to `Init` and `InitTouch`.

## Install

```sh
go get github.com/saracalihan/kobogfx
```

Build for the Kobo (32-bit ARM): `CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build`.

## Example

```go
import gfx "github.com/saracalihan/kobogfx"

func main() {
    gfx.Init("/dev/fb0")             // in the emulator: "/tmp/kobo-emu/fb0"
    defer gfx.Close()                // also releases the touch grab

    gfx.ClearBackground(gfx.WHITE)
    gfx.DrawRectangle(60, 450, 220, 220, gfx.RED)
    gfx.DrawText("Hello Kobo!", 60, 200, 48, gfx.BLACK)
    gfx.EndDrawing()                 // refresh the panel

    gfx.InitTouch("")                // "" = find the device automatically
    btn := gfx.Rect{X: 60, Y: 450, W: 220, H: 220}
    for {
        gfx.WaitTouch(0)             // sleeps until an event arrives, then updates the state
        if gfx.IsTouchPressed(btn) {
            gfx.DrawRectangle(btn.X, btn.Y, btn.W, btn.H, gfx.BLUE)
            gfx.RefreshRectEx(btn.X, btn.Y, btn.W, btn.H, gfx.GC16, false)
        }
    }
}
```

## API overview

**Screen and refresh**

| Function | Description |
|---|---|
| `Init(fbPath)` | Opens `/dev/fb0` (device) or `.../fb0` (emulator); it detects which one it is |
| `Close()` | Closes everything |
| `GetScreenWidth()`, `GetScreenHeight()` | Screen size |
| `EndDrawing()` | Refreshes the whole screen |
| `RefreshRect(x, y, w, h)` | Refreshes a region with the default mode |
| `RefreshRectEx(x, y, w, h, wf, full)` | Refreshes a region with a chosen waveform and full/partial mode |
| `SetRefreshMode(wf, full)` | Changes the default waveform (initially `GC16`, full) |

Waveforms: `INIT`, `DU` (fast black/white), `GC16` (best grays), `GL16`, `GLR16`, `A2` (fastest).

**Drawing**

`ClearBackground`, `DrawPixel`, `GetPixel`, `DrawLine`, `DrawLineEx` (thick), `DrawRectangle`, `DrawRectangleLines` (thick), `DrawCircle`, `DrawCircleLines`, `DrawTriangle`. Coordinates outside the screen are silently clipped.

**Colors**

`BLACK`, `WHITE`, `RED`, `GREEN`, `BLUE`, `YELLOW`, `ORANGE`, `PURPLE`, `PINK`, `GRAY`, `LIGHTGRAY`, `DARKGRAY` and the other raylib colors. Helpers: `RGB`, `RGBA`, `Fade` (alpha blending).

**Text**

`DrawText(text, x, y, size, color)`, `DrawTextEx(font, ...)`, `MeasureText`, `MeasureTextEx`. Fonts are `FontRegular`, `FontBold` and `FontMono`, embedded in the binary, so no font files are needed on the device. Latin characters including Turkish letters (ğ ü ş ı ö ç İ) are supported. `\n` starts a new line.

**Touch**

| Function | Description |
|---|---|
| `InitTouch(path)` | Starts listening for touch (after `Init`). `""` finds the device automatically |
| `WaitTouch(timeout)` | Waits for an event (0 = forever), then updates the state |
| `UpdateTouch()` | Updates the state manually (only for polling loops that do not use `WaitTouch`) |
| `IsTouchPressed(rect)` | A finger went down inside `rect` since the last update |
| `IsTouchDown(rect)` | A finger is currently down inside `rect` |
| `IsTouchReleased(rect)` | A finger lifted inside `rect` since the last update |
| `GetTouchPointCount()`, `GetTouchPosition(i)` | Number of fingers down and their screen positions |
| `SetTouchTransform(swap, mirrorX, mirrorY)` | Changes the raw-to-screen coordinate mapping (Clara Colour default: swap + mirrorX) |
| `CloseTouch()` | Stops listening |

**Touch grab:** on a Kobo, `InitTouch` takes exclusive access to the touch device with `EVIOCGRAB`. While your program runs, Nickel and other processes receive no touches; they come back after `CloseTouch`, `Close`, or when the process exits. Quick taps are not lost: a finger that goes down and up between two updates is reported as both `Pressed` and `Released`.

