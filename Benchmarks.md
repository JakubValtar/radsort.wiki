<a name="benchmarks">Sorting random, uniformly distributed values.</a>

These results are for [`radsort::unopt::sort`](https://docs.rs/radsort/latest/radsort/unopt/index.html). Unlike [`radsort::sort`](https://docs.rs/radsort/latest/radsort/index.html), the `unopt` version sorts the slice by all bytes of the key, not only the ones which differ between the keys, so the charts below can be considered worst-case.

High times per element when sorting short slices are caused by a constant overhead per byte of the key (calculating bucket offsets and verifying that key mapping did not change during sorting). The total running time does not change much for short slices, the constant overhead just gets spread between a growing number of elements.

As with all benchmarks, take these with a grain of salt and run your own to see how `radsort` behaves in your use case.

*Benchmarked with Criterion on Windows 10, i7-8750H @ 2.2 GHz (disabled Turbo Boost)*

Jump to: [u8/i8](#sorting-u8i8) | [u16/i16](#sorting-u16i16) | [u32/i32](#sorting-u32i32) | [u64/i64](#sorting-u64i64) | [u128/i128](#sorting-u128i128) | [f32](#sorting-f32) | [f64](#sorting-f64)

## Sorting u8/i8

![Sorting random u8/i8](https://i.imgur.com/ZAV3un9.png)

[Back to top](#benchmarks)

## Sorting u16/i16

![Sorting random u16/i16](https://i.imgur.com/ocWalyT.png)

[Back to top](#benchmarks)

## Sorting u32/i32

![Sorting random u32/i32](https://i.imgur.com/vwJuJAo.png)

[Back to top](#benchmarks)

## Sorting u64/i64

![Sorting random u64/i64](https://i.imgur.com/KvoCqcC.png)

[Back to top](#benchmarks)

## Sorting u128/i128

![Sorting random u128/i128](https://i.imgur.com/0JFFaoK.png)

[Back to top](#benchmarks)

## Sorting f32

![Sorting random f32](https://i.imgur.com/PeephGH.png)

[Back to top](#benchmarks)

## Sorting f64

![Sorting random f64](https://i.imgur.com/H8Gm1fi.png)

[Back to top](#benchmarks)
