## Content
- [Limitations](#limitations)
- [Initialization](#initialization)
- [Configuration](#configuration)
- [Usage](#usage)

## Limitations
In it's currently state, the `Ads131Module` imposes a few limitation, mostly defined by the hardware configuration of the chip.
The interface assumes that:
- The SPI mode is always Asynchronous Slave
- The Device Words are always 24-bits wide
- Hamming is always off
- Frame Mode is always fixed (6 words long)
- VREF is always 2.442V

These limitations will be fixed in a future version of the API.

## Initialization
To instantiate an ADS131 module in your application, you must first configure a SPI peripheral in the CubeMX software, then instantiate a [`SpiModule`](https://github.com/cep20/Tornatech-shared/wiki/SPI-Module). 
If you want to use interrupts on the `DRDY` signal or the `DONE` signal, you must active the interrupts **after** configuring the `AdsModule`!

```cpp
void MyApplication::InitializeModules()
{
  SpiModule* spiModule = new SpiModule(&hspi1, "spi1");
  AddModule(spiModule);

  AddModule(new AdsModule(spiModule, "ads"));
}

## Configuration
To configure the `AdsModule`, you need to use the `ADS::Config` structure, which contains the following members:
### `ADS::Pins pins`
Four GPIO needs to be configured in order to properly use the `AdsModule`: `chipSelect`, `reset`, `dataReady` and `done`. Each `Pin` consists of a pointer to the GPIO port and the pin number of that port.

### `ADS::SampleRate sampleRate`
Defaults to `ADS::SampleRate::Hz1000`.
The sample rate of the ADS131.
Can take one of the following values:
- `Hz1000`: 1kHz
- `Hz2000`: 2kHz
- `Hz4000`: 4kHz
- `Hz5120`: 5.12kHz
- `Hz5333`: 5.333kHz
- `Hz8000`: 8kHz
- `Hz10240`: 10.24kHz
- `Hz10667`: 10.667kHz
- `Hz16000`: 16kHz
- `Hz20480`: 20.48kHz
- `Hz21333`: 21.333kHz
- `Hz32000`: 32kHz
- `Hz42667`: 42.667kHz
- `Hz64000`: 64kHz
- `Hz85333`: 85.333kHz
- `Hz128000`: 128kHz

### `ADS::Hamming hamming`
Defaults to `ADS::Hamming::Off`
Selects if the ADS131 uses hamming codes or not.
Can be `Enable` or `Disable`.

### `ADS::WordSize wordSize`
Can only be changed by hardware.
Select the size of SPI words, in bits.
Can be:
- `Size16` for 16 bits words
- `Size24` for 24 bits words
- `Size32` for 32 bits words

### `ADS::SpiMode spiMode`
Can only be changed by hardware.
The mode used by the ADS131 for SPI communication.
Can be:
- `SynchronousMaster`
- `SynchronousSlave`
- `AsynchronousSlave`

### `ADS::Threshold threshold`
Defaults to `ADS::Threshold::P95`.
Threshold that will trigger an error in the ADS131 if the input voltage goes above.
Can be:
- `P95`: Threshold is 95% of VDD
- `P92`: Threshold is 92.5% of VDD
- `P87`: Threshold is 87.5% of VDD
- `P85`: Threshold is 85% of VDD
- `P80`: Threshold is 80% of VDD
- `P75`: Threshold is 75% of VDD
- `P70`: Threshold is 70% of VDD


### `ADS::Delay highZDelay`
Defaults to `ADS::Delay::Ns12`.
This is the hold time between the last SCLK falling edge to DOUT 3-state.
Can be:
- `Ns6`: Between 6ns and 20ns
- `Ns8`: Between 8ns and 27ns
- `Ns10`: Between 10ns and 43ns
- `Ns12`: Between 12ns and 47ns

### `ADS::Delay doneDelay`
Defaults to `ADS::Delay::Ns12`.
This is the propagation delay time between SCLK failing edge to DONE falling edge.
Can be:
- `Ns6`: Between 6ns and 21ns
- `Ns8`: Between 8ns and 27ns
- `Ns10`: Between 10ns and 32ns
- `Ns12`: Between 12ns and 36ns

### `ADS::ClockSource clockSource`
Defaults to `ADS::ClockSource::CLKIN`.
The source of ICLK, the internal clock that the ADC operates on.
Can be:
- `CLKIN`: An external signal or a crystal oscillator connected to `XTAL1/CLKIN` and `XTAL2`
- `SCLK`: The SCLK can be internally routed to be set as ICLK. This mode is only available in synchronous slave interface mode. `CLKIN/XTAL1` must be connected to GND and `XTAL2` must be unconnected.

### `ADS::Resolution resolution`
Defaults to `ADS::Resolution::HighRes`.
Allows the selection of a high performance mode and a low power mode.
Can be:
- `LowRes`: Low power mode, `fMOD`limited to 1.05MHz
- `HighRes`: High resolution mode, `fMOD` limited to 4.25MHz

### `ADS::ClockDivision clockInDivision`
Defaults to `ADS::ClockDivision::Div2`.

### `ADS::ClockDivision modulatorClockDivision`
Defaults to `ADS::ClockDivision::Div2`.

### `ADS::Oversampling oversampling`
Defaults to `ADS::Oversampling::Ovr4096`.

### `ADS::Enable enable`
Defaults to `ADS::Enable::Enable`.

### `ADS::DigitalGain ch1DigitalGain`
Defaults to `ADS::DigitalGain::Gain1`.

### `ADS::DigitalGain ch2DigitalGain`
Defaults to `ADS::DigitalGain::Gain1`.

### `ADS::DigitalGain ch3DigitalGain`
Defaults to `ADS::DigitalGain::Gain1`.

### `ADS::DigitalGain ch4DigitalGain`
Defaults to `ADS::DigitalGain::Gain1`.

### `ADS::InternalReferenceEnable internalReferenceEnable`
Defaults to `ADS::InternalReferenceEnable::Enable`.

### `ADS::NegativeChargePumpEnable negativeChargePumpEnable`
Defaults to `ADS::NegativeChargePumpEnable::Disable`.

### `ADS::ReferenceVoltage referenceVoltage`
Defaults to `ADS::ReferenceVoltage::Ref2V442`.

### `ADS::WatchdogEnable watchdogEnable`
Defaults to `ADS::WatchdogEnable::Disable`.

### `ADS::CrcMode crcMode`
Defaults to `ADS::CrcMode::All`.

### `ADS::FrameMode frameMode`
Defaults to `ADS::FrameMode::Dynamic`.

### `ADS::CrcEnable crcEnable`
Defaults to `ADS::CrcEnable::Disable`.

## Usage