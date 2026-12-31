# OutParm support via `FUNC_HasOutParms` (opt-in for consumers)

## Why this exists

Some functions declare out parameters, but the dumped `UFunction` in the source binary does not carry the `FUNC_HasOutParms` flag. Consumers that reconstruct functions (e.g. Suzie) then warn and create the function without `out-parm` support:

```
LogSuzie: Warning: FindOrCreateFunction: /Script/ASF.FOWRevertedReaderManager:Vector_WorldToMinimapUV has OutParm params but jmap lacks FUNC_HasOutParms
```

Note that this particular warning is a **false positive**: as the example below shows, that function's only `CPF_OutParm` property is its `ReturnValue`, which Unreal always marks `CPF_OutParm | CPF_ReturnParm`.

UnrealHeaderTool sets `FUNC_HasOutParms` only for a non-return `CPF_OutParm` (`ComputeFunctionParametersSize`:`!(Flags & CPF_ReturnParm) && (Flags & CPF_OutParm)`), so the source dump is correct to leave the flag unset — and to keep warning, a consumer's check must exclude `CPF_ReturnParm` (see "Consumer guidance").

`jmap_dumper` additionally normalizes the flag at dump time so that dumps are self-consistent for genuine out parameters: any function (including delegate signature functions) with at least one **non-return** out parameter also carries `FUNC_HasOutParms`. Consumers may ignore the flag entirely — **support is opt-in** — but consumers that do reconstruct out parms can rely on it instead of warning and dropping them.

## Where the data lives in a `.jmap`

Both `Function` and `Delegate` objects (Issue #28) carry `function_flags`.

The flag values are the same bit names/numbers as in Unreal Engine:

| Element | Value | Meaning |
|---|---|---|
| `FUNC_HasOutParms` (`function_flags`) | `0x00400000` | The function has one or more out parameters |
| `CPF_Parm` (`flags` on a property) | `0x0080` | The property is a function parameter |
| `CPF_OutParm` (`flags` on a property) | `0x0100` | The parameter is passed by reference (out) |
| `CPF_ReturnParm` (`flags` on a property) | `0x0400` | The parameter is the return value |

Flag fields serialize as the `|`-joined flag names, e.g.
`"function_flags": "FUNC_Delegate | FUNC_HasOutParms | FUNC_Public"` and `"flags": "CPF_Parm | CPF_OutParm"`.

Example — a real function that correctly does **not** carry the flag (abridged from a dump):

```json
"/Script/ASF.FOWRevertedManagerActor:WorldToMinimapUV": {
  "type": "Function",
  "function_flags": "FUNC_Final | FUNC_Native | FUNC_Public | FUNC_HasDefaults | FUNC_BlueprintCallable | FUNC_BlueprintPure | FUNC_Const",
  "properties": [
    { "name": "Position",    "type": "StructProperty", "struct": "/Script/CoreUObject.Vector",
      "flags": "CPF_Parm | CPF_ZeroConstructor | CPF_IsPlainOldData | ..." },
    { "name": "ReturnValue", "type": "StructProperty", "struct": "/Script/CoreUObject.Vector2D",
      "flags": "CPF_Parm | CPF_OutParm | CPF_ZeroConstructor | CPF_ReturnParm | ..." }
  ]
}
```

The only `CPF_OutParm` here is on `ReturnValue`, which is also `CPF_ReturnParm`: Unreal marks the return slot `CPF_OutParm` because the VM writes the result through it, but a return value is not a user out parameter, and the source binary likewise leaves `FUNC_HasOutParms` unset.

Consumers checking for out parms **must exclude `CPF_ReturnParm`** — counting any `CPF_OutParm` would false-positive on functions like this one.

The function in the Suzie warning above, `/Script/ASF.FOWRevertedReaderManager:Vector_WorldToMinimapUV`, has the identical shape (`Vector`, `LevelName`, `SubLevelName` in-params, only `ReturnValue` carrying `CPF_OutParm`), so that warning fires only if the consumer's check fails to exclude the return parameter.

## Producer guarantee

For dumps produced by `jmap_dumper` at or after this change:

- If any direct property of a function is a non-return parameter with `CPF_OutParm`, then `function_flags` contains `FUNC_HasOutParms`.
- The flag is only ever **added** when evidenced by `CPF_OutParm` parameters; a flag present in the source binary is never cleared.
- The normalization runs on live dumps and on `--jmap <old.jmap>` re-emits, so older dumps gain the flag without re-dumping from a process/minidump.
- Detection uses only the function's direct properties. `CPF_OutParm` on a nested struct field is not a function out parameter and does not set the flag. The return parameter (`CPF_ReturnParm`) likewise does not count.

## Consumer guidance (opt-in)

Consumers that reconstruct functions in Unreal Engine should, when creating the function:

1. Create each parameter property from `properties`, applying `CPF_OutParm` to exactly those with `CPF_Parm | CPF_OutParm` (excluding the return parameter), so the reconstructed function matches the original signature.
2. If any such out parameter exists, set `FUNC_HasOutParms` on the created `UFunction` (in Rust: `function_flags.contains(EFunctionFlags::FUNC_HasOutParms)`; in other languages, check the token/value above). With the producer guarantee, this check now agrees with the parameters in the dump for genuine out parameters.
3. Any "has OutParm params but lacks FUNC_HasOutParms" diagnostic must use the same predicate — a **non-return** `CPF_Parm | CPF_OutParm` property present while the flag is absent. Counting `ReturnValue` reproduces the false-positive warning on `Vector_WorldToMinimapUV` above, which correctly has neither a non-return out parameter nor the flag.

For dumps predating this normalization, treat non-return `CPF_OutParm` parameters as authoritative: synthesize `FUNC_HasOutParms` on reconstruction instead of warning or dropping the out parms. (Exclude `CPF_ReturnParm` — see the `WorldToMinimapUV` example above — or return values will false-positive.) Synthesizing the flag from a genuine out parameter is safe: the flag is redundant given the parameters.

Consumers that do not reconstruct out parms need no changes: the flag is an ordinary `function_flags` bit that can be ignored.

## Backward compatibility

- Purely additive: one redundant bit is OR-ed into `function_flags` when evidenced. No fields are added, removed, or retyped.
- Rust consumers using the `jmap` crate already parse the token (`EFunctionFlags::FUNC_HasOutParms`). Consumers parsing flag-name strings with a strict allowlist should add `FUNC_HasOutParms` to it.
- "Old dump, new consumer": parameters remain authoritative (see above).
- "New dump, old consumer": the function is unchanged except for the extra flag token/bit, which a consumer that ignores `function_flags` never sees.

## Validating a dump

```powershell
# Functions flagged as having out parms:
Select-String -Path output.jmap -Pattern 'FUNC_HasOutParms' | Measure-Object

# Negative cases (the Suzie-warning function and its sibling): only
# ReturnValue has CPF_OutParm, so the flag must stay absent in both:
Select-String -Path output.jmap -Pattern 'Vector_WorldToMinimapUV' -Context 0,25
Select-String -Path output.jmap -Pattern 'FOWRevertedManagerActor:WorldToMinimapUV' -Context 0,25
```

The dumper also logs `Set FUNC_HasOutParms on N function(s) with out parms` when normalization changes a live dump.