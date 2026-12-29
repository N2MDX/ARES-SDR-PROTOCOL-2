========================================================================
ARES SDR  —  PROTOCOL 2 EDITION  —  by N2MDX Unlimited
Version 1.0.273  (December 2026)
========================================================================

ARES SDR (Protocol 2) is the OpenHPSDR Protocol 2 edition of ARES SDR: a
full Windows SDR console that connects directly to Protocol 2 radios over
Ethernet and runs the in-house ARES DSP engine. It is maintained
separately from the Protocol 1 build and from the all-in-one ARES SDR Pro.

RADIOS (OpenHPSDR Protocol 2)
  - ANAN-7000DLE, ANAN-8000DLE, ANAN-G2 and ANAN-G2-1K (including the
    G2 Ultra / Saturn).
  - Brick 2 (ANAN-10E / Hermes class) and Brick 3 (ANAN-100D /
    Angelia class).
  - DISCOVER RADIOS finds Protocol 2 radios on your network; CONNECT
    starts a direct receive / transmit session - no third-party host
    program required.
  - For Protocol 1 radios (Hermes Lite 2, Brick) use the ARES SDR
    Protocol 1 build instead; connecting a Protocol 1 radio here is
    blocked with a note pointing to that build.

KEY FEATURES
  - Dual-receiver spectrum and waterfall with click-to-tune, RX1 / RX2
    VFOs, band / mode / filter controls and selectable 2D / 3D / 4D
    waterfall views.
  - In-house ARES DSP: RX and TX 10-band EQ, noise reduction, filters,
    AGC, the Studio Rack processor, and a transmit chain with a
    look-ahead limiter.
  - PureSignal predistortion page and AMU antenna-matching support.
  - CW decoder window, a contact LOG with ADIF export, and the live HF
    Propagation dashboard (band conditions, solar / geomagnetic data and
    a day-night map).
  - VNA and AF Scope tools.
  - Built-in Kenwood TS-2000 CAT server (serial and TCP) so external
    programs such as WSJT-X can control ARES over CAT while audio is
    carried by a virtual audio cable.
  - Skins, knobs and meters artwork, a responsive / maximizable layout,
    and optional online status and live chat on N2MDX.com.

BUILD
  - Run SETUP.bat on Windows to compile, then RUN.bat to start.
    BUILD.ps1 compiles ARES.cs and ARESHost.cs into the executables.
    See CHANGELOG.txt for the full version history.

========================================================================
