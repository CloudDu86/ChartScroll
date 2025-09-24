# ChartScroll

A MetaTrader 5 indicator that adds navigation buttons to the chart so you can quickly jump to a target time, shift the chart left or right by a fixed number of bars, and snap back to the most recent candles.

## Features
- Jump to a specific date and time using the `InpTargetTime` input.
- Shift the visible window by a configurable number of bars (`InpRelStep`).
- Return to the latest bar with a single click.
- Buttons automatically reposition when the chart size changes.

## Installation
1. Copy `ChartScroll_gpt.mq5` into your MQL5 Indicators folder (e.g. `MQL5/Indicators`).
2. Compile the indicator in MetaEditor.
3. Attach `ChartScroll_gpt` to any chart in MetaTrader 5.

## Usage
- `Go To`: jumps to the configured `InpTargetTime`.
- `<<`: shifts the chart left by `InpRelStep` bars.
- `>>`: shifts the chart right by `InpRelStep` bars.
- `Latest`: moves the chart to the most recent data.

Adjust the inputs to suit your workflow.

