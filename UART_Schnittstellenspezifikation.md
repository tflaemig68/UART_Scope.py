# UART-Schnittstellenspezifikation

Diese Spezifikation beschreibt den UART-Datenverkehr zwischen PID-Scope und
Steuergerät gemäß `TOF_Scope.py`.

## Serielle Verbindung

| Parameter | Wert |
| --- | --- |
| Baudrate | 128000 Baud |
| Datenbits | 8 |
| Parität | Keine |
| Stoppbits | 1 |
| Flusssteuerung | Keine |

Der COM-Port wird aus den verfügbaren seriellen Schnittstellen ausgewählt.
`COM8` wird bevorzugt, wenn dieser Port verfügbar ist.

## PID-Befehl (PID-Scope → Steuergerät)

Der Befehl umfasst 13 Bytes. Alle mehrbyteigen Zahlen sind little-endian.

| Offset | Länge | Typ | Bedeutung |
| ---: | ---: | --- | --- |
| 0 | 1 | uint8 | Sync-Byte `0xA5` |
| 1 | 1 | uint8 | Sync-Byte `0x5A` |
| 2 | 1 | uint8 | Gruppe, gültig von 1 bis 32 |
| 3 | 2 | int16 | Sollhöhe in ganzen Millimetern, gültig von 0 bis 300 |
| 5 | 2 | int16 | KP als vorzeichenbehafteter Festkommawert |
| 7 | 2 | int16 | KI als vorzeichenbehafteter Festkommawert |
| 9 | 2 | int16 | KD als vorzeichenbehafteter Festkommawert |
| 11 | 2 | uint16 | CRC über Bytes 0 bis 10, little-endian |

KP, KI und KD verwenden den Skalierungsfaktor 1000:

`reeller Wert = int16-Wert / 1000`

Damit entspricht ein Schritt einer Auflösung von `0,001`. Der darstellbare
Bereich je Parameter ist `-32,768` bis `32,767`. Beispielsweise wird `0,001`
als Integer `1` übertragen.

Die CRC wird mit `binascii.crc_hqx` berechnet: Polynom `0x1021`, Startwert
`0xFFFF`. Die CRC-Bytes werden anschließend little-endian angefügt.

Beim Start wird der aktuelle Parametersatz gesendet. Geänderte Parameter
werden während der Verbindung erneut übertragen.

## Telemetrie (Steuergerät → PID-Scope)

Jeder Telemetrie-Frame umfasst 8 Bytes. Die zwei Sync-Bytes werden gefolgt von
drei vorzeichenbehafteten 16-Bit-Werten; alle Werte sind little-endian.

| Offset | Länge | Typ | Bedeutung im PID-Scope |
| ---: | ---: | --- | --- |
| 0 | 1 | uint8 | Sync-Byte `0x55` |
| 1 | 1 | uint8 | Sync-Byte `0xAA` |
| 2 | 2 | int16 | Istwert (mm) |
| 4 | 2 | int16 | Sollwert (mm) |
| 6 | 2 | int16 | Stellwert (%) |

Der Telemetrie-Parser synchronisiert anhand von `0x55 0xAA` und prüft keine
Prüfsumme. Die drei Nutzwerte werden in der Reihenfolge des Frames als
Istwert, Sollwert und Stellwert verarbeitet.
