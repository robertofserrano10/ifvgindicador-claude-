//@version=6
indicator("PLS 2.0", overlay=true, max_lines_count=500, max_boxes_count=500, max_labels_count=500)

// =========================
// 0) GLOBAL HELPERS
// =========================
get_line_type(_style) => _style == 'Solid' ? line.style_solid : _style == 'Dashed' ? line.style_dashed : line.style_dotted
s2pos(p) => p=="top_left"?position.top_left:
     p=="top_center"?position.top_center:
     p=="top_right"?position.top_right:
     p=="middle_left"?position.middle_left:
     p=="middle_center"?position.middle_center:
     p=="middle_right"?position.middle_right:
     p=="bottom_left"?position.bottom_left:
     p=="bottom_center"?position.bottom_center:
     position.bottom_right


s2size(s) => s=="tiny"?size.tiny: s=="small"?size.small: s=="large"?size.large: s=="huge"?size.huge: size.normal

// Define colorNone once for FVGs and other sections
var color colorNone = color.new(color.white, 100)

// ===== QUICK PANEL (Master Toggles) =====
grpQP = "Quick Panel"
// Day range & PD labels
qp_day        = input.bool(false, "Show: Custom Day Range", group=grpQP, tooltip="Master switch for the 6pmâ†’6pm day box, midline, and PDH/PDL helpers.")
qp_pd_labels  = input.bool(false, "Show: PDH/PDL Labels",   group=grpQP, tooltip="Show only the text tags (PDH/PDL). Lines are controlled by PDH/PDL Rays.")
qp_pdrays     = input.bool(false, "Show: PDH/PDL Rays",     group=grpQP, tooltip="Show the prior day's high/low horizontal rays.")
// Killzones
qp_kz         = input.bool(false, "Show: Killzones",        group=grpQP, tooltip="Master switch for ICT Killzone boxes and features.")
qp_kz_pivots  = input.bool(false, "KZ: Pivots",             group=grpQP, tooltip="Enable HI/LO pivot lines for each killzone.")
qp_kz_mid     = input.bool(false, "KZ: Midpoint",           group=grpQP, tooltip="Show midpoint line for each killzone (depends on Pivots ON).")
qp_kz_labels  = input.bool(false, "KZ: Labels",             group=grpQP, tooltip="Show HI/LO pivot labels (depends on Pivots ON).")
// Equal High/Low
qp_eql        = input.bool(false, "Show: Equal Highs/Lows", group=grpQP, tooltip="Master switch for EQH/EQL detection and lines.")
// FVGs
qp_fvg        = input.bool(false, "Show: FVGs",             group=grpQP, tooltip="Master switch for Fair Value Gaps.")
qp_fvg_up     = input.bool(false, "FVG: UP",                group=grpQP, tooltip="Show only bullish (up) FVGs.")
qp_fvg_dn     = input.bool(false, "FVG: DOWN",              group=grpQP, tooltip="Show only bearish (down) FVGs.")
qp_fvg_ce     = input.bool(false, "FVG: CE Midline",        group=grpQP, tooltip="Show the midline (consequent encroachment) inside each FVG.")
// NY Markers (added)
qp_nymarkers  = input.bool(false, "Show: NY Markers (09:30 & 11:00 ET)", group=grpQP, tooltip="Master switch for two vertical lines at 09:30 and 11:00 ET.")
// Checklist & Timer
qp_checklist  = input.bool(false, "Show: Checklist",        group=grpQP, tooltip="Toggle the 20â€‘row onâ€‘chart checklist.")
qp_timer      = input.bool(false, "Show: Timer",            group=grpQP, tooltip="Toggle the barâ€‘close countdown timer panel.")


// ===== 1) CUSTOM DAY 6pm->6pm with 50% + PDH/PDL =====
grpDay = "Custom Day (6pm->6pm)"
useCustomDay = input.bool(true, "Enable", group=grpDay)
dayAnchorHour = input.int(18, "Day Anchor Hour (start)", minval=0, maxval=23, group=grpDay)
rangeBoxCol = input.color(color.new(color.blue, 85), "Today Range Fill", group=grpDay, tooltip="Fill color of today's 6pmâ†’6pm range box.")
rangeMidCol = input.color(color.new(color.white, 0), "50% Midline", group=grpDay, tooltip="Color of the day's 50% line.")
rangeMidW   = input.int(2, "Midline Width", minval=1, maxval=5, group=grpDay, tooltip="Line width for the 50% midline.")
pdhCol = input.color(color.new(color.lime, 0), "PDH Color", group=grpDay, tooltip="Color for priorâ€‘day high ray.")
pdlCol = input.color(color.new(color.red, 0),  "PDL Color", group=grpDay, tooltip="Color for priorâ€‘day low ray.")
pdWidth= input.int(1, "PD Ray Width", minval=1, maxval=4, group=grpDay, tooltip="Line width for PDH/PDL rays.")
pdStyle= get_line_type(input.string("Dotted", "PD Ray Style", options=["Solid","Dashed","Dotted"], group=grpDay, tooltip="Line style for PDH/PDL rays."))
pdMinGapBars = input.int(5, "Min Bars Between PD redraws", minval=0, maxval=500, group=grpDay)
// PDH/PDL label controls
showPDLabels   = input.bool(true,  "Show PDH/PDL Text", group=grpDay, tooltip="Show small PDH/PDL text tags at the priorâ€‘day levels.")
pdhText        = input.string("PDH", "PDH Text", group=grpDay, tooltip="Custom text for priorâ€‘day high label.")
pdlText        = input.string("PDL", "PDL Text", group=grpDay, tooltip="Custom text for priorâ€‘day low label.")
pdLabSide      = input.string("Right", "Label Side", options=["Left","Right"], group=grpDay, tooltip="Which side of the chart the label hugs when updating.")
pdLabTextCol   = input.color(color.white, "Label Text Color", group=grpDay, tooltip="Text color for PDH/PDL labels.")
pdLabBgCol     = input.color(color.new(color.black, 100), "Label Background", group=grpDay, tooltip="Background color for PDH/PDL labels (set 100% transparent to hide background).")
pdLabSizeOpt   = input.string("small", "Label Size", options=["tiny","small","normal","large","huge"], group=grpDay, tooltip="Font size for PDH/PDL labels.")

// ===== PDH/PDL Mitigation Labels — inputs only (logic wired in FASE 5) =====
grpPDMit         = "PDH/PDL Mitigation Labels"
showPDMitLabels  = input.bool(true,   "Show PDH/PDL Mitigation Labels",  group=grpPDMit, tooltip="Show a label on the candle that takes out PDH or PDL.")
pdhMitText       = input.string("PDH Taken", "PDH Mitigation Text",      group=grpPDMit, tooltip="Text shown on the candle that breaks PDH.")
pdlMitText       = input.string("PDL Taken", "PDL Mitigation Text",      group=grpPDMit, tooltip="Text shown on the candle that breaks PDL.")
pdhMitBgCol      = input.color(color.new(color.red,   0), "PDH Label Color",  group=grpPDMit, tooltip="Background color for the PDH mitigation label.")
pdlMitBgCol      = input.color(color.new(color.green, 0), "PDL Label Color",  group=grpPDMit, tooltip="Background color for the PDL mitigation label.")
pdMitTextCol     = input.color(color.white, "Mitigation Text Color",     group=grpPDMit, tooltip="Text color for both mitigation labels.")
pdMitSizeOpt     = input.string("small", "Mitigation Label Size", options=["tiny","small","normal","large","huge"], group=grpPDMit, tooltip="Font size for mitigation labels.")
pdMitOffsetTicks = input.int(10, "Mitigation Label Offset (ticks)", minval=0, group=grpPDMit, tooltip="Vertical offset in ticks from the wick tip.")
pdhMitStyleOpt   = input.string("Down", "PDH Label Style", options=["Down","Up","Left","Right"], group=grpPDMit, tooltip="Arrow style for the PDH mitigation label.")
pdlMitStyleOpt   = input.string("Up",   "PDL Label Style", options=["Down","Up","Left","Right"], group=grpPDMit, tooltip="Arrow style for the PDL mitigation label.")

f_pdMitStyle(s) =>
    s=="Down"  ? label.style_label_down  :
    s=="Up"    ? label.style_label_up    :
    s=="Left"  ? label.style_label_left  :
    label.style_label_right

// Effective flags
bool eff_useCustomDay = useCustomDay and qp_day
bool eff_showPDRays   = qp_pdrays and eff_useCustomDay
bool eff_showPDLabels = showPDLabels and qp_pd_labels and eff_useCustomDay

// day key (chart TZ)
f_dayKey(hh) =>
    sessStart = timestamp(year, month, dayofmonth, hh, 0)
    time < sessStart ? timestamp(year, month, dayofmonth, hh, 0) - 24*60*60*1000 : timestamp(year, month, dayofmonth, hh, 0)

var int __prevKey = na
var float dHi = na
var float dLo = na
var int dHiBar = na
var int dLoBar = na
var box dayBox = na
var line dayMid = na
var line vPDH = na
var line vPDL = na
var label labPDH = na
var label labPDL = na
var float prevDayHigh = na
var float prevDayLow = na
var int prevDayHighBar = na
var int prevDayLowBar = na
var int lastPDCreateBar = na

if eff_useCustomDay
    currKey = f_dayKey(dayAnchorHour)
    isNew = na(__prevKey) or currKey != __prevKey
    if isNew
        prevDayHigh := dHi
        prevDayLow  := dLo
        prevDayHighBar := dHiBar
        prevDayLowBar  := dLoBar
        dHi := high
        dLo := low
        dHiBar := bar_index
        dLoBar := bar_index
        if not na(dayBox)
            box.delete(dayBox)
        if not na(dayMid)
            line.delete(dayMid)
        dayBox := na
        dayMid := na
        canCreate = na(lastPDCreateBar) or (bar_index - lastPDCreateBar >= pdMinGapBars)
        if canCreate
            if not na(vPDH)
                line.delete(vPDH)
            if not na(vPDL)
                line.delete(vPDL)
            if not na(labPDH)
                label.delete(labPDH)
            if not na(labPDL)
                label.delete(labPDL)
            if eff_showPDRays and not na(prevDayHighBar)
                vPDH := line.new(prevDayHighBar, prevDayHigh, bar_index, prevDayHigh, extend=extend.right, color=pdhCol, width=pdWidth, style=pdStyle)
            if eff_showPDLabels and not na(prevDayHighBar)
                labPDH := label.new(prevDayHighBar, prevDayHigh, pdhText, style = pdLabSide=="Right"?label.style_label_right:label.style_label_left, textcolor=pdLabTextCol, color=pdLabBgCol, size = s2size(pdLabSizeOpt))
            if eff_showPDRays and not na(prevDayLowBar)
                vPDL := line.new(prevDayLowBar, prevDayLow, bar_index, prevDayLow, extend=extend.right, color=pdlCol, width=pdWidth, style=pdStyle)
            if eff_showPDLabels and not na(prevDayLowBar)
                labPDL := label.new(prevDayLowBar, prevDayLow, pdlText, style = pdLabSide=="Right"?label.style_label_right:label.style_label_left, textcolor=pdLabTextCol, color=pdLabBgCol, size = s2size(pdLabSizeOpt))
            lastPDCreateBar := bar_index
        // If rays/labels are currently disabled, clean up any previously created ones
        if not eff_showPDRays
            if not na(vPDH)
                line.delete(vPDH)
                vPDH := na
            if not na(vPDL)
                line.delete(vPDL)
                vPDL := na
        if not eff_showPDLabels
            if not na(labPDH)
                label.delete(labPDH)
                labPDH := na
            if not na(labPDL)
                label.delete(labPDL)
                labPDL := na
        __prevKey := currKey
    else
        if high > dHi
            dHi := high
            dHiBar := bar_index
        if low < dLo
            dLo := low
            dLoBar := bar_index
    if na(dayBox)
        dayBox := box.new(bar_index, dHi, bar_index, dLo, bgcolor=rangeBoxCol, border_color=na)
    box.set_right(dayBox, bar_index)
    box.set_top(dayBox, dHi)
    box.set_bottom(dayBox, dLo)
    mid = (dHi + dLo) / 2.0
    // Keep the 50% line inside the range box bounds
    _leftX  = box.get_left(dayBox)
    _rightX = box.get_right(dayBox)
    if na(dayMid)
        dayMid := line.new(_leftX, mid, _rightX, mid, xloc=xloc.bar_index, extend=extend.none, color=rangeMidCol, width=rangeMidW)
    else
        line.set_xy1(dayMid, _leftX, mid)
        line.set_xy2(dayMid, _rightX, mid)
    // keep PDH/PDL rays horizontal (and respect Quick Panel)
    if eff_showPDRays and not na(vPDH) and not na(prevDayHigh)
        line.set_x2(vPDH, bar_index)
        line.set_y1(vPDH, prevDayHigh)
        line.set_y2(vPDH, prevDayHigh)
    else if not eff_showPDRays and not na(vPDH)
        line.delete(vPDH)
        vPDH := na

    if eff_showPDRays and not na(vPDL) and not na(prevDayLow)
        line.set_x2(vPDL, bar_index)
        line.set_y1(vPDL, prevDayLow)
        line.set_y2(vPDL, prevDayLow)
    else if not eff_showPDRays and not na(vPDL)
        line.delete(vPDL)
        vPDL := na

    if eff_showPDLabels and not na(labPDH)
        label.set_x(labPDH, nz(prevDayHighBar, bar_index))
        label.set_y(labPDH, prevDayHigh)
        label.set_text(labPDH, pdhText)
        label.set_style(labPDH, pdLabSide=="Right"?label.style_label_right:label.style_label_left)
        label.set_textcolor(labPDH, pdLabTextCol)
        label.set_color(labPDH, pdLabBgCol)
        label.set_size(labPDH, s2size(pdLabSizeOpt))
    if eff_showPDLabels and not na(labPDL)
        label.set_x(labPDL, nz(prevDayLowBar, bar_index))
        label.set_y(labPDL, prevDayLow)
        label.set_text(labPDL, pdlText)
        label.set_style(labPDL, pdLabSide=="Right"?label.style_label_right:label.style_label_left)
        label.set_textcolor(labPDL, pdLabTextCol)
        label.set_color(labPDL, pdLabBgCol)
        label.set_size(labPDL, s2size(pdLabSizeOpt))
    if not eff_showPDLabels
        if not na(labPDH)
            label.delete(labPDH)
            labPDH := na
        if not na(labPDL)
            label.delete(labPDL)
            labPDL := na

// ===== 2) ICT Killzones â€” 1:1 core from ICTKillzones & Pivots [TFO] =====
// Helper from source
get_size(x) =>
    result = switch x
        'Auto' => size.auto
        'Tiny' => size.tiny
        'Small' => size.small
        'Normal' => size.normal
        'Large' => size.large
        'Huge' => size.huge

// --- Settings (exact names)
var g_SETTINGS      = "Settings"
max_days            = input.int(3, "Session Drawing Limit", 1, tooltip = "Only this many drawings will be kept on the chart, for each selected drawing type (killzone boxes, pivot lines, open lines, etc.)", group = g_SETTINGS)
tf_limit            = input.timeframe("30", "Timeframe Limit", tooltip = "Drawings will not appear on timeframes greater than or equal to this", group = g_SETTINGS)
gmt_tz              = input.string('America/New_York', "Timezone", options = ['America/New_York','GMT-12','GMT-11','GMT-10','GMT-9','GMT-8','GMT-7','GMT-6','GMT-5','GMT-4','GMT-3','GMT-2','GMT-1','GMT+0','GMT+1','GMT+2','GMT+3','GMT+4','GMT+5','GMT+6','GMT+7','GMT+8','GMT+9','GMT+10','GMT+11','GMT+12','GMT+13','GMT+14'], tooltip = "Note GMT is not adjusted to reflect Daylight Saving Time changes", group = g_SETTINGS)
lbl_size            = get_size(input.string('Normal', "Label Size", options = ['Auto', 'Tiny', 'Small', 'Normal', 'Large', 'Huge'], tooltip = "The size of all labels", group = g_SETTINGS))
txt_color           = input.color(color.black, "Text Color", tooltip = "The color of all label and table text", group = g_SETTINGS)
use_cutoff          = input.bool(false, "Drawing Cutoff Time", inline = "CO", tooltip = "When enabled, all pivots and open price lines will stop extending at this time", group = g_SETTINGS)
cutoff              = input.session("1800-1801", "", inline = "CO", group = g_SETTINGS)

// --- Killzone inputs (exact)
var g_KZ            = "Killzones"
show_kz             = input.bool(true, "Show Killzone Boxes", inline = "KZ", group = g_KZ, tooltip="Draw session boxes for selected killzones.")
show_kz_text        = input.bool(true, "Display Text", inline = "KZ", group = g_KZ, tooltip="Show the session name centered in each box.")

use_asia            = input.bool(true, "", inline = "ASIA", group = g_KZ, tooltip="Enable the Asia session.")
as_txt              = input.string("Asia", "", inline = "ASIA", group = g_KZ, tooltip="Label text for the Asia session box.")
asia                = input.session("2000-0000", "", inline = "ASIA", group = g_KZ, tooltip="Session time in the selected timezone.")
as_color            = input.color(color.blue, "", inline = "ASIA", group = g_KZ, tooltip="Box/pivot color for Asia.")

use_london          = input.bool(true, "", inline = "LONDON", group = g_KZ, tooltip="Enable the London session.")
lo_txt              = input.string("London", "", inline = "LONDON", group = g_KZ, tooltip="Label text for the London session box.")
london              = input.session("0200-0500", "", inline = "LONDON", group = g_KZ, tooltip="Session time in the selected timezone.")
lo_color            = input.color(color.red, "", inline = "LONDON", group = g_KZ, tooltip="Box/pivot color for London.")

use_nyam            = input.bool(true, "", inline = "NYAM", group = g_KZ, tooltip="Enable the NY AM session.")
na_txt              = input.string("NY AM", "", inline = "NYAM", group = g_KZ, tooltip="Label text for the NY AM session box.")
nyam                = input.session("0930-1100", "", inline = "NYAM", group = g_KZ, tooltip="Session time in the selected timezone.")
na_color            = input.color(#089981, "", inline = "NYAM", group = g_KZ, tooltip="Box/pivot color for NY AM.")

use_nylu            = input.bool(true, "", inline = "NYLU", group = g_KZ, tooltip="Enable the NY Lunch session.")
nl_txt              = input.string("NY Lunch", "", inline = "NYLU", group = g_KZ, tooltip="Label text for the NY Lunch session box.")
nylu                = input.session("1200-1300", "", inline = "NYLU", group = g_KZ, tooltip="Session time in the selected timezone.")
nl_color            = input.color(color.yellow, "", inline = "NYLU", group = g_KZ, tooltip="Box/pivot color for NY Lunch.")

use_nypm            = input.bool(true, "", inline = "NYPM", group = g_KZ, tooltip="Enable the NY PM session.")
np_txt              = input.string("NY PM", "", inline = "NYPM", group = g_KZ, tooltip="Label text for the NY PM session box.")
nypm                = input.session("1330-1600", "", inline = "NYPM", group = g_KZ, tooltip="Session time in the selected timezone.")
np_color            = input.color(color.purple, "", inline = "NYPM", group = g_KZ, tooltip="Box/pivot color for NY PM.")

box_transparency    = input.int(70, "Box Transparency", 0, 100, group = g_KZ, tooltip="Opacity of killzone boxes (0=solid, 100=transparent).")
text_transparency   = input.int(50, "Text Transparency", 0, 100, group = g_KZ, tooltip="Opacity of killzone text labels.")


// --- Pivot inputs (exact)
var g_LABELS        = "Killzone Pivots"
show_pivots         = input.bool(true, "Show Pivots", inline = "PV", group = g_LABELS, tooltip="Draw high/low pivot lines for each killzone.")
use_alerts          = input.bool(true, "Alert Broken Pivots", inline = "PV", tooltip = "The desired killzones must be enabled at the time that an alert is created, along with the show pivots option, in order for alerts to work", group = g_LABELS)
show_midpoints      = input.bool(false, "Show Pivot Midpoints", inline = "mp", group = g_LABELS, tooltip="Draw midpoint line between pivot high/low.")
stop_midpoints      = input.bool(true, "Stop Once Mitigated", inline = "mp", group = g_LABELS, tooltip="Stop midpoint line when price trades through it.")
show_labels         = input.bool(true, "Show Pivot Labels", inline = "LB", tooltip = "Show labels denoting each killzone's high and low. Optionally choose to show the price of each level. Right side will show labels on the right-hand side of the chart until they are reached", group = g_LABELS)
label_price         = input.bool(false, "Display Price", inline = "LB", group = g_LABELS, tooltip="Append price to pivot labels.")
label_right         = input.bool(false, "Right Side", inline = "LB", group = g_LABELS, tooltip="Pin pivot labels to the right edge until reached.")
ext_pivots          = input.string("Until Mitigated", "Extend Pivots...", options = ['Until Mitigated', 'Past Mitigation'], group = g_LABELS, tooltip="Whether pivot lines stop at mitigation or continue past it.")
ext_which           = input.string("Most Recent", "...From Which Sessions", options = ['Most Recent', 'All'], group = g_LABELS, tooltip="Extend pivots from the latest session only or from all sessions.")

ash_str             = input.string("AS.H", "Killzone 1 Labels", inline = "L_AS", group = g_LABELS)
asl_str             = input.string("AS.L", "", inline = "L_AS", group = g_LABELS)

loh_str             = input.string("LO.H", "Killzone 2 Labels", inline = "L_LO", group = g_LABELS)
lol_str             = input.string("LO.L", "", inline = "L_LO", group = g_LABELS)

nah_str             = input.string("NYAM.H", "Killzone 3 Labels", inline = "L_NA", group = g_LABELS)
nal_str             = input.string("NYAM.L", "", inline = "L_NA", group = g_LABELS)

nlh_str             = input.string("NYL.H", "Killzone 4 Labels", inline = "L_NL", group = g_LABELS)
nll_str             = input.string("NYL.L", "", inline = "L_NL", group = g_LABELS)

nph_str             = input.string("NYPM.H", "Killzone 5 Labels", inline = "L_NP", group = g_LABELS)
npl_str             = input.string("NYPM.L", "", inline = "L_NP", group = g_LABELS)

kzp_style           = get_line_type(input.string(defval = 'Solid', title = "Pivot Style", options = ['Solid', 'Dotted', 'Dashed'], inline = "KZP", group = g_LABELS, tooltip="Line style for pivot HI/LO."))
kzp_width           = input.int(1, "", inline = "KZP", group = g_LABELS, tooltip="Line width for pivot HI/LO.")
kzm_style           = get_line_type(input.string(defval = 'Dotted', title = "Midpoint Style", options = ['Solid', 'Dotted', 'Dashed'], inline = "KZM", group = g_LABELS, tooltip="Line style for midpoint line."))
kzm_width           = input.int(1, "", inline = "KZM", group = g_LABELS, tooltip="Line width for midpoint line.")

// --- Quick Panel wiring (effective flags; computed after pivot inputs exist)
eff_show_kz         = qp_kz and show_kz
eff_show_pivots     = qp_kz and qp_kz_pivots and show_pivots
eff_show_midpoints  = eff_show_pivots and qp_kz_mid and show_midpoints
eff_show_labels     = eff_show_pivots and qp_kz_labels and show_labels

// --- Types (exact)
type kz
    string _title
    box[] _box
    line[] _hi_line
    line[] _md_line
    line[] _lo_line
    label[] _hi_label
    label[] _lo_label
    bool[] _hi_valid
    bool[] _md_valid
    bool[] _lo_valid
    float[] _range_store
    float _range_current

// --- Instances (exact names)
var as_kz = kz.new(as_txt, array.new_box(), array.new_line(), array.new_line(), array.new_line(), array.new_label(), array.new_label(), array.new_bool(), array.new_bool(), array.new_bool(), array.new_float())
var lo_kz = kz.new(lo_txt, array.new_box(), array.new_line(), array.new_line(), array.new_line(), array.new_label(), array.new_label(), array.new_bool(), array.new_bool(), array.new_bool(), array.new_float())
var na_kz = kz.new(na_txt, array.new_box(), array.new_line(), array.new_line(), array.new_line(), array.new_label(), array.new_label(), array.new_bool(), array.new_bool(), array.new_bool(), array.new_float())
var nl_kz = kz.new(nl_txt, array.new_box(), array.new_line(), array.new_line(), array.new_line(), array.new_label(), array.new_label(), array.new_bool(), array.new_bool(), array.new_bool(), array.new_float())
var np_kz = kz.new(np_txt, array.new_box(), array.new_line(), array.new_line(), array.new_line(), array.new_label(), array.new_label(), array.new_bool(), array.new_bool(), array.new_bool(), array.new_float())

// --- Time flags (exact)
t_as = not na(time("", asia, gmt_tz))
t_lo = not na(time("", london, gmt_tz))
t_na = not na(time("", nyam, gmt_tz))
t_nl = not na(time("", nylu, gmt_tz))
t_np = not na(time("", nypm, gmt_tz))
t_co = not na(time("", cutoff, gmt_tz))

var transparent = #ffffff00
var ext_current = ext_which == 'Most Recent'
var ext_past = ext_pivots == 'Past Mitigation'

// --- Small helpers from source
get_box_color(color c) => color.new(c, box_transparency)
get_text_color(color c) => color.new(c, text_transparency)

update_price_string(label L, float P) =>
    S = label.get_text(L)
    pre = str.substring(S, 0, str.pos(S, " "))
    str.trim(pre)
    label.set_text(L, str.format("{0} ({1})", pre, P))

// --- Pruning & adjustments (exact logic)
del_kz(kz k) =>
    if k._box.size() > max_days
        box.delete(array.pop(k._box))
    if k._hi_line.size() > max_days
        line.delete(array.pop(k._hi_line))
        line.delete(array.pop(k._lo_line))
        k._hi_valid.pop()
        k._lo_valid.pop()
        if show_midpoints
            line.delete(array.pop(k._md_line))
            k._md_valid.pop()
    if k._hi_label.size() > max_days
        label.delete(array.pop(k._hi_label))
        label.delete(array.pop(k._lo_label))

adjust_in_kz(kz kz, bool t) =>
    if t
        box.set_right(kz._box.get(0), time)
        box.set_top(kz._box.get(0), math.max(box.get_top(kz._box.get(0)), high))
        box.set_bottom(kz._box.get(0), math.min(box.get_bottom(kz._box.get(0)), low))
        kz._range_current := box.get_top(kz._box.get(0)) - box.get_bottom(kz._box.get(0))
        if eff_show_pivots and kz._hi_line.size() > 0
            line.set_x2(kz._hi_line.get(0), time)
            if high > line.get_y1(kz._hi_line.get(0))
                line.set_xy1(kz._hi_line.get(0), time, high)
                line.set_xy2(kz._hi_line.get(0), time, high)
            line.set_x2(kz._lo_line.get(0), time)
            if low < line.get_y1(kz._lo_line.get(0))
                line.set_xy1(kz._lo_line.get(0), time, low)
                line.set_xy2(kz._lo_line.get(0), time, low)
            if eff_show_midpoints
                line.set_x2(kz._md_line.get(0), time)
                line.set_xy1(kz._md_line.get(0), time, math.avg(line.get_y2(kz._hi_line.get(0)), line.get_y2(kz._lo_line.get(0))))
                line.set_xy2(kz._md_line.get(0), time, math.avg(line.get_y2(kz._hi_line.get(0)), line.get_y2(kz._lo_line.get(0))))
        if eff_show_labels and kz._hi_label.size() > 0
            if label_right
                label.set_x(kz._hi_label.get(0), time)
                label.set_x(kz._lo_label.get(0), time)
            if high > label.get_y(kz._hi_label.get(0))
                label.set_xy(kz._hi_label.get(0), time, high)
                if label_price
                    update_price_string(kz._hi_label.get(0), high)
            if low < label.get_y(kz._lo_label.get(0))
                label.set_xy(kz._lo_label.get(0), time, low)
                if label_price
                    update_price_string(kz._lo_label.get(0), low)

adjust_out_kz(kz kz, bool t) =>
    if kz._box.size() > 0 and eff_show_pivots
        for i = 0 to kz._box.size() - 1
            if not ext_current or (ext_current and i == 0)
                if ext_past ? true : (kz._hi_valid.get(i) == true)
                    line.set_x2(kz._hi_line.get(i), time)
                    if eff_show_labels and label_right
                        label.set_x(kz._hi_label.get(i), time)
                if high > line.get_y1(kz._hi_line.get(i)) and kz._hi_valid.get(i) == true
                    if use_alerts and i == 0
                        alert("Broke "+kz._title+" High", alert.freq_once_per_bar)
                    kz._hi_valid.set(i, false)
                    if eff_show_labels and label_right
                        label.set_style(kz._hi_label.get(0), label.style_label_down)
                else if (use_cutoff ? t_co : false)
                    kz._hi_valid.set(i, false)
                if ext_past ? true : (kz._lo_valid.get(i) == true)
                    line.set_x2(kz._lo_line.get(i), time)
                    if eff_show_labels and label_right
                        label.set_x(kz._lo_label.get(i), time)
                if low < line.get_y1(kz._lo_line.get(i)) and kz._lo_valid.get(i) == true
                    if use_alerts and i == 0
                        alert("Broke "+kz._title+" Low", alert.freq_once_per_bar)
                    kz._lo_valid.set(i, false)
                    if eff_show_labels and label_right
                        label.set_style(kz._lo_label.get(0), label.style_label_up)
                else if (use_cutoff ? t_co : false)
                    kz._lo_valid.set(i, false)
                if eff_show_midpoints and not t
                    if stop_midpoints ? (kz._md_valid.get(i) == true) : true
                        line.set_x2(kz._md_line.get(i), time)
                        if kz._md_valid.get(i) == true and low <= line.get_y1(kz._md_line.get(i)) and high >= line.get_y1(kz._md_line.get(i))
                            kz._md_valid.set(i, false)
            else
                break

manage_kz(kz kz, bool use, bool t, color c, string box_txt, string hi_txt, string lo_txt) => 
    if timeframe.in_seconds("") <= timeframe.in_seconds(tf_limit) and use
        if t and not t[1]
            _c = get_box_color(c)
            _t = get_text_color(c)
            kz._box.unshift(box.new(time, high, time, low, xloc = xloc.bar_time, border_color = eff_show_kz ? _c : na, bgcolor = eff_show_kz ? _c : na, text = (eff_show_kz and show_kz_text) ? box_txt : na, text_color = _t))
            if eff_show_pivots
                kz._hi_line.unshift(line.new(time, high, time, high, xloc = xloc.bar_time, style = kzp_style, color = c, width = kzp_width))
                kz._lo_line.unshift(line.new(time, low, time, low, xloc = xloc.bar_time, style = kzp_style, color = c, width = kzp_width))
                if eff_show_midpoints
                    kz._md_line.unshift(line.new(time, math.avg(high, low), time, math.avg(high, low), xloc = xloc.bar_time, style = kzm_style, color = c, width = kzm_width))
                    array.unshift(kz._md_valid, true)
                array.unshift(kz._hi_valid, true)
                array.unshift(kz._lo_valid, true)
                if eff_show_labels
                    _hi_txt = label_price ? str.format("{0} ({1})", hi_txt, high) : hi_txt
                    _lo_txt = label_price ? str.format("{0} ({1})", lo_txt, low)  : lo_txt
                    if label_right
                        kz._hi_label.unshift(label.new(time, high, _hi_txt, xloc = xloc.bar_time, color = transparent, textcolor = txt_color, style = label.style_label_left, size = lbl_size))
                        kz._lo_label.unshift(label.new(time, low,  _lo_txt, xloc = xloc.bar_time, color = transparent, textcolor = txt_color, style = label.style_label_left, size = lbl_size))
                    else
                        kz._hi_label.unshift(label.new(time, high, _hi_txt, xloc = xloc.bar_time, color = transparent, textcolor = txt_color, style = label.style_label_down, size = lbl_size))
                        kz._lo_label.unshift(label.new(time, low,  _lo_txt, xloc = xloc.bar_time, color = transparent, textcolor = txt_color, style = label.style_label_up, size = lbl_size))
            del_kz(kz)
        adjust_in_kz(kz, t)
        adjust_out_kz(kz, t)

// --- Drive sessions (exact calls)
manage_kz(as_kz, use_asia, t_as, as_color, as_txt, ash_str, asl_str)
manage_kz(lo_kz, use_london, t_lo, lo_color, lo_txt, loh_str, lol_str)
manage_kz(na_kz, use_nyam, t_na, na_color, na_txt, nah_str, nal_str)
manage_kz(nl_kz, use_nylu, t_nl, nl_color, nl_txt, nlh_str, nll_str)
manage_kz(np_kz, use_nypm, t_np, np_color, np_txt, nph_str, npl_str)

// ===== 2.1) NY Session Time Markers (09:30 & 11:00 ET) =====
grpNYM = "NY Session Markers"
ny_enable      = input.bool(true,  "Enable NY Markers", group=grpNYM)
ny_keepDays    = input.int(10,     "Keep days (prune)", minval=1, maxval=60, group=grpNYM)
// Times (America/New_York)
ny1_h          = input.int(9,      "Marker #1 Hour (ET)",  minval=0, maxval=23, group=grpNYM)
ny1_m          = input.int(30,     "Marker #1 Minute (ET)",minval=0, maxval=59, group=grpNYM)
ny2_h          = input.int(11,     "Marker #2 Hour (ET)",  minval=0, maxval=23, group=grpNYM)
ny2_m          = input.int(0,      "Marker #2 Minute (ET)",minval=0, maxval=59, group=grpNYM)
// Line styles
ny1_col        = input.color(color.new(color.teal, 0),   "Marker #1 Line Color", group=grpNYM)
ny1_w          = input.int(2,       "Marker #1 Width",   minval=1, maxval=5, group=grpNYM)
ny1_style      = get_line_type(input.string("Dashed", "Marker #1 Style", options=["Solid","Dashed","Dotted"], group=grpNYM))
ny2_col        = input.color(color.new(color.purple, 0), "Marker #2 Line Color", group=grpNYM)
ny2_w          = input.int(2,       "Marker #2 Width",   minval=1, maxval=5, group=grpNYM)
ny2_style      = get_line_type(input.string("Dotted", "Marker #2 Style", options=["Solid","Dashed","Dotted"], group=grpNYM))
// Text labels
ny_show_text   = input.bool(true,   "Show Text on Markers", group=grpNYM)
ny1_text       = input.string("NY Open 9:30", "Marker #1 Text", group=grpNYM)
ny2_text       = input.string("NY 11:00",     "Marker #2 Text", group=grpNYM)
ny_txt_col     = input.color(color.white,      "Text Color", group=grpNYM)
ny_txt_bg      = input.color(color.new(color.black, 80), "Text Background", group=grpNYM)
ny_txt_sizeStr = input.string("small", "Text Size", options=["tiny","small","normal","large","huge"], group=grpNYM)
ny_txt_pos     = input.string("Top", "Text Position", options=["Top","Middle","Bottom"], group=grpNYM)
ny_txt_offTk   = input.int(20,    "Text Offset (ticks)", minval=0, group=grpNYM)
ny_margin_ticks = input.int(50000,    "Vertical margin (ticks)", minval=0, group=grpNYM)
ny_full_height = input.bool(false, "Full Height Lines", group=grpNYM)

// Quick Panel wiring for NY markers
bool eff_ny = qp_nymarkers and ny_enable

f_2d(x) => x < 10 ? "0" + str.tostring(x) : str.tostring(x)

// Build a 1-minute session string like "0930-0931" in ET
f_minuteSess(h, m) =>
    _h2 = m == 59 ? h + 1 : h
    _m2 = (m + 1) % 60
    f_2d(h) + f_2d(m) + "-" + f_2d(_h2) + f_2d(_m2)

// Returns true on the first bar of that ET minute
f_hitET(h, m) =>
    _sess = f_minuteSess(h, m)
    _on   = not na(time("", _sess, "America/New_York"))
    _on and not _on[1]

// Where to place the text on the bar
f_labelY(pos) => pos=="Top"? high + ny_txt_offTk*syminfo.mintick : pos=="Bottom"? low - ny_txt_offTk*syminfo.mintick : (high+low)/2.0

var line[] ny_lines = array.new_line()
var label[] ny_labs = array.new_label()

f_pushLine(l) => array.unshift(ny_lines, l)
f_pushLab (l) => array.unshift(ny_labs,  l)

f_pruneNY() =>
    // keep roughly ny_keepDays*2 markers max (two per day typical)
    _max = ny_keepDays * 2
    while array.size(ny_lines) > _max
        line.delete(array.pop(ny_lines))
    while array.size(ny_labs) > _max
        label.delete(array.pop(ny_labs))
    0

if eff_ny
    // Marker #1
    if f_hitET(ny1_h, ny1_m)
        float __top1 = na
        float __bot1 = na
        if ny_full_height
            __top1 := high + 1e6 * syminfo.mintick
            __bot1 := low  - 1e6 * syminfo.mintick
        else
            __top1 := high + ny_margin_ticks * syminfo.mintick
            __bot1 := low  - ny_margin_ticks * syminfo.mintick
        _ln1 = line.new(time, __top1, time, __bot1, xloc=xloc.bar_time, color=ny1_col, width=ny1_w, style=ny1_style)
        f_pushLine(_ln1)
        if ny_show_text
            _ly1 = f_labelY(ny_txt_pos)
            _lb1 = label.new(time, _ly1, ny1_text, xloc=xloc.bar_time, yloc=yloc.price, style=label.style_label_down, textcolor=ny_txt_col, color=ny_txt_bg, size=s2size(ny_txt_sizeStr))
            f_pushLab(_lb1)
        f_pruneNY()
    // Marker #2
    if f_hitET(ny2_h, ny2_m)
        float __top2 = na
        float __bot2 = na
        if ny_full_height
            __top2 := high + 1e6 * syminfo.mintick
            __bot2 := low  - 1e6 * syminfo.mintick
        else
            __top2 := high + ny_margin_ticks * syminfo.mintick
            __bot2 := low  - ny_margin_ticks * syminfo.mintick
        _ln2 = line.new(time, __top2, time, __bot2, xloc=xloc.bar_time, color=ny2_col, width=ny2_w, style=ny2_style)
        f_pushLine(_ln2)
        if ny_show_text
            _ly2 = f_labelY(ny_txt_pos)
            _lb2 = label.new(time, _ly2, ny2_text, xloc=xloc.bar_time, yloc=yloc.price, style=label.style_label_down, textcolor=ny_txt_col, color=ny_txt_bg, size=s2size(ny_txt_sizeStr))
            f_pushLab(_lb2)
        f_pruneNY()
else
    // Quick Panel/Enable off: remove any existing NY markers
    while array.size(ny_lines) > 0
        line.delete(array.pop(ny_lines))
    while array.size(ny_labs) > 0
        label.delete(array.pop(ny_labs))


// ===== 3) Equal Highs/Lows (configurable like client's request) =====
grpEQL = "Equal Highs/Lows (UAlgo)"
showEQL       = input.bool(true, "Enable", group=grpEQL)
eqlMinBars    = input.int(0, "Minimum Distance (candles/bars)", minval=0, group=grpEQL)
realTimeMode  = input.bool(true, "Realtime Mode", group=grpEQL)
eqlTF         = input.string("Current", "Timeframe", options=["Current","60","240"], tooltip="Detect EQH/EQL using this timeframe (60=1H, 240=4H).", group=grpEQL)
eqlCreateTags = input.bool(true, "Create per-line EQH/EQL tags", group=grpEQL, tooltip="Place small EQH/EQL text near each detected equal high/low line.")
eqlLblPHText  = input.string("EQH", "High Label Text", group=grpEQL, tooltip="Text shown above equalâ€‘high lines.")
eqlLblPLText  = input.string("EQL", "Low Label Text",  group=grpEQL, tooltip="Text shown below equalâ€‘low lines.")
eqlLblSizeStr = input.string("tiny", "Label Size", options=["tiny","small","normal","large"], group=grpEQL, tooltip="Font size for EQH/EQL perâ€‘line tags.")
eqlLblTxtCol  = input.color(color.white, "Label Text Color", group=grpEQL, tooltip="Text color for EQH/EQL perâ€‘line tags.")
eqlLblBgCol   = input.color(color.new(color.black, 0), "Label Background", group=grpEQL, tooltip="Background color for EQH/EQL tags (set to 100% transparent for no background).")
// Tag labels on each EQ line
maxEqTagBack = input.int(400, "Max EQ tag lookback (bars)", minval=50, maxval=5000, group=grpEQL, tooltip="Limits tag placement far back in history to avoid errors/perf hits.")
var eqlTagOffTicks = 600
var label[] eqhTagArr = array.new_label()
var label[] eqlTagArr = array.new_label()

// Appearance
eqhColor      = input.color(color.lime,  "Line Color: Highs", group=grpEQL, tooltip="Color used for EQH (equal highs) lines.")
eqlColor      = input.color(color.red,   "Line Color: Lows",  group=grpEQL, tooltip="Color used for EQL (equal lows) lines.")
eqWidth       = input.int(1, "Line Width", minval=1, maxval=4, group=grpEQL, tooltip="Stroke width for EQ lines.")
eqStyleStr    = input.string("Solid", "Style", options=["Solid","Dashed","Dotted"], group=grpEQL, tooltip="Stroke style for EQ lines.")
eqExtendRight = input.bool(false, "Extend Line Right", group=grpEQL, tooltip="Extend EQ lines to the right indefinitely.")
eqStyle       = get_line_type(eqStyleStr)

// Effective EQL flag
eff_showEQL = showEQL and qp_eql

// Detection
atrLen     = input.int(200, "ATR Length to calculate threshold", minval=1, group=grpEQL)
threshFrac = input.float(0.10, "Threshold", minval=0.0, maxval=1.0, step=0.1, group=grpEQL)

tfEql = eqlTF == "Current" ? timeframe.period : eqlTF
atrTF = request.security(syminfo.tickerid, tfEql, ta.atr(atrLen))
thr = atrTF * threshFrac

left  = math.max(1, eqlMinBars)
right = realTimeMode ? 1 : left
ph = request.security(syminfo.tickerid, tfEql, ta.pivothigh(high, left, right))
pl = request.security(syminfo.tickerid, tfEql, ta.pivotlow(low,  left, right))

var float prevHigh = na
var int   prevHighBar = na
var float prevLow  = na
var int   prevLowBar  = na

var line[] eqhLines = array.new_line()
var line[] eqlLines = array.new_line()

// Draw a horizontal EQ line and create a tracking tag "EQH"/"EQL"
f_drawEQ(x0, y0, x1, y1, col, _arr, _tagArr, _txt, _dir) =>
    ln = line.new(x0, y0, x1, y1, width=eqWidth, style=eqStyle, color=col, extend=eqExtendRight ? extend.right : extend.none)
    array.push(_arr, ln)
    _yOff  = y1 + _dir * (eqlTagOffTicks * syminfo.mintick)
    _xMidRaw = math.round((x0 + x1) / 2.0)
    _xMin    = bar_index - maxEqTagBack
    _xCapped = math.max(_xMin, math.min(_xMidRaw, bar_index))
    // Draw a text label at midpoint above/below using style_none
    _txtLabelY = y1 + (_dir * (eqlTagOffTicks * syminfo.mintick))
    _txtLabel = label.new(_xCapped, _txtLabelY, _txt,
                         xloc=xloc.bar_index, yloc=yloc.price,
                         style=label.style_none, textcolor=col,
                         color=na, size=s2size(eqlLblSizeStr))
    // Tag labels (optional)
    if eqlCreateTags
        array.push(_tagArr, _txtLabel)
    0

if eff_showEQL
    if not na(ph)
        if not na(prevHigh)
            mx = math.max(ph, prevHigh)
            mn = math.min(ph, prevHigh)
            if mx < mn + thr
                x0 = na(prevHighBar) ? bar_index - right : prevHighBar
                x1 = bar_index - right
                f_drawEQ(x0, prevHigh, x1, ph, eqhColor, eqhLines, eqhTagArr, eqlLblPHText, +1)
        prevHigh     := ph
        prevHighBar  := bar_index - right
    if not na(pl)
        if not na(prevLow)
            mx = math.max(pl, prevLow)
            mn = math.min(pl, prevLow)
            if mn > mx - thr
                x0L = na(prevLowBar) ? bar_index - right : prevLowBar
                x1L = bar_index - right
                f_drawEQ(x0L, prevLow, x1L, pl, eqlColor, eqlLines, eqlTagArr, eqlLblPLText, -1)
        prevLow      := pl
        prevLowBar   := bar_index - right


// ===== 7) PLS SWEEP ENGINE =====
grpSweep = "PLS Sweep Engine"

enableSweepEngine    = input.bool(true,  "Enable Sweep Engine",         group=grpSweep)
showSweepLabels      = input.bool(true,  "Show Sweep Labels",            group=grpSweep)
usePDLevels          = input.bool(true,  "Use PDH/PDL",                  group=grpSweep)
useAsiaLondon        = input.bool(true,  "Use Asia/London",              group=grpSweep)
sweepMaxBarsToIFVG   = input.int(80,     "Max Bars Sweep â†’ IFVG",       minval=1, maxval=500, group=grpSweep, tooltip="IFVG is only valid if it forms within this many bars of the sweep.")
sweepFvgLookbackBars = input.int(20,     "FVG Lookback Before Sweep",   minval=0, maxval=100, group=grpSweep, tooltip="How many bars before the sweep bar to look back for a qualifying FVG.")

// --- helper: read y1 from index-0 of a pivot line array
f_linePrice(line[] arr) =>
    array.size(arr) > 0 ? line.get_y1(array.get(arr, 0)) : na

// --- frozen session levels (captured once on the first bar after session closes)
var float asiaFinalHigh   = na
var float asiaFinalLow    = na
var float londonFinalHigh = na
var float londonFinalLow  = na

// freeze bar trackers â€” sweep blocked on the same bar as the freeze
var int asiaFrozenBar   = na
var int londonFrozenBar = na

if t_as[1] and not t_as
    asiaFinalHigh := f_linePrice(as_kz._hi_line)
    asiaFinalLow  := f_linePrice(as_kz._lo_line)
    asiaFrozenBar := bar_index

if t_lo[1] and not t_lo
    londonFinalHigh := f_linePrice(lo_kz._hi_line)
    londonFinalLow  := f_linePrice(lo_kz._lo_line)
    londonFrozenBar := bar_index

// --- level aliases
asiaHigh   = useAsiaLondon ? asiaFinalHigh   : na
asiaLow    = useAsiaLondon ? asiaFinalLow    : na
londonHigh = useAsiaLondon ? londonFinalHigh : na
londonLow  = useAsiaLondon ? londonFinalLow  : na
pdh        = usePDLevels   ? prevDayHigh     : na
pdl        = usePDLevels   ? prevDayLow      : na

// --- persistent one-shot swept flags
var bool asiaHighSwept   = false
var bool asiaLowSwept    = false
var bool londonHighSwept = false
var bool londonLowSwept  = false
var bool pdhSwept        = false
var bool pdlSwept        = false

// Reset session flags at session close (same bar as freeze)
if t_as[1] and not t_as
    asiaHighSwept := false
    asiaLowSwept  := false

if t_lo[1] and not t_lo
    londonHighSwept := false
    londonLowSwept  := false

// Reset PDH/PDL flags on new day
var int lastDayKey = na
currDayKey = f_dayKey(dayAnchorHour)
if currDayKey != lastDayKey
    pdhSwept   := false
    pdlSwept   := false
    lastDayKey := currDayKey

// --- sweep allowed only after the freeze bar has fully closed
asiaSweepAllowed   = not na(asiaFrozenBar)   and bar_index > asiaFrozenBar   and not t_as
londonSweepAllowed = not na(londonFrozenBar) and bar_index > londonFrozenBar and not t_lo

// --- sweep name tracker
var string lastSweepName = ""

// --- detection (wick-based; blocked on freeze bar and while session is active)
sweepHigh = false
sweepLow  = false

if enableSweepEngine and useAsiaLondon and asiaSweepAllowed and not asiaHighSwept and not na(asiaHigh) and high > asiaHigh
    asiaHighSwept := true
    sweepHigh     := true
    lastSweepName := "Asia High"

if enableSweepEngine and useAsiaLondon and asiaSweepAllowed and not asiaLowSwept and not na(asiaLow) and low < asiaLow
    asiaLowSwept  := true
    sweepLow      := true
    lastSweepName := "Asia Low"

if enableSweepEngine and useAsiaLondon and londonSweepAllowed and not londonHighSwept and not na(londonHigh) and high > londonHigh
    londonHighSwept := true
    sweepHigh       := true
    lastSweepName   := "London High"

if enableSweepEngine and useAsiaLondon and londonSweepAllowed and not londonLowSwept and not na(londonLow) and low < londonLow
    londonLowSwept  := true
    sweepLow        := true
    lastSweepName   := "London Low"

if enableSweepEngine and usePDLevels and not pdhSwept and not na(pdh) and high > pdh
    pdhSwept      := true
    sweepHigh     := true
    lastSweepName := "PDH"

if enableSweepEngine and usePDLevels and not pdlSwept and not na(pdl) and low < pdl
    pdlSwept      := true
    sweepLow      := true
    lastSweepName := "PDL"

// --- debug labels
if showSweepLabels and sweepHigh
    label.new(bar_index, high, "Sweep High\n" + (na(lastSweepName) ? "" : lastSweepName), style=label.style_label_down, color=color.red,   textcolor=color.white, size=size.small)

if showSweepLabels and sweepLow
    label.new(bar_index, low,  "Sweep Low\n"  + (na(lastSweepName) ? "" : lastSweepName), style=label.style_label_up,   color=color.green, textcolor=color.white, size=size.small)

// --- global sweep context (consumed by IFVG engine below and future BUY/SELL engine)
var bool sweepHighActive = false
var bool sweepLowActive  = false
var int  sweepBarIndex   = na

if sweepHigh
    sweepHighActive := true
    sweepLowActive  := false
    sweepBarIndex   := bar_index

if sweepLow
    sweepLowActive  := true
    sweepHighActive := false
    sweepBarIndex   := bar_index

// ===== 4) Fair Value Gaps â€” UI/behavior per client's private spec =====
grpFVG = "FVGs x PM"

fvgOffsetBars   = input.int(10,  "FVG Offset",  minval=1, group=grpFVG, tooltip="Horizontal length of each FVG box to the right (bars).")
fvgColUp        = input.color(color.new(#2E8B57, 80), "", inline="UPCOL", group=grpFVG, tooltip="Fill color for bullish (up) FVGs.")
fvgColDn        = input.color(color.new(#8B0000, 80), "", inline="UPCOL", group=grpFVG, tooltip="Fill color for bearish (down) FVGs.")

minSize         = input.float(1.0, "Minimum Size", minval=0.0, group=grpFVG)
showSize        = input.bool(true, "Show Size?", inline="SZ", group=grpFVG, tooltip="Show numeric size inside the box (rounded in chosen units).")
sizeUnits       = input.string("Points", "", options=["Points","Ticks"], inline="SZ", group=grpFVG)
sizeLabelSize   = input.string("small", "", options=["tiny","small","normal","large","huge"], inline="SZ", group=grpFVG, tooltip="Font size for the numeric size text.")
fvgRound       = input.bool(false, "Round Size", group=grpFVG, tooltip="When ON: Points are rounded to 0.5; Ticks to nearest whole. When OFF: Values are shown with one decimal.")
labelPos        = input.string("Center", "Label Position", options=["Left","Center","Right"], group=grpFVG, tooltip="Horizontal position of the size text inside the FVG.")
fvgLblBg        = input.color(color.new(#363a45, 100), " ", group=grpFVG, tooltip="(Reserved) Size text background. Keep at 100% transparent for plain text.")

mitType         = input.string("Close", "Mitigation Type", options=["Close","Wick"], group=grpFVG)
statusInputs    = input.bool(true, "Inputs in status line", group=grpFVG, tooltip="Echo key FVG settings to the status line for quick reference.")

// --- IFVG inputs  [CHANGE C â€” new group added]
grpIFVG        = "IFVG"
ifvg_enable    = input.bool(true,   "Enable IFVG",         group=grpIFVG, tooltip="When ON: a FVG that is fully closed through becomes an Inverse FVG instead of being deleted.")
ifvgColBull    = input.color(color.new(#1a6b3c, 70), "Bullish IFVG Color", group=grpIFVG, tooltip="Color for IFVGs that expect a bullish reaction (born from a bearish FVG).")
ifvgColBear    = input.color(color.new(#6b1a1a, 70), "Bearish IFVG Color", group=grpIFVG, tooltip="Color for IFVGs that expect a bearish reaction (born from a bullish FVG).")
ifvgMaxAge     = input.int(200, "Max Age (bars)", minval=1, maxval=500, group=grpIFVG, tooltip="IFVG zones older than this many bars are removed automatically.")
ifvgShowLabels = input.bool(true,   "Show IFVG Labels",    group=grpIFVG, tooltip="Show IFVGâ†‘ / IFVGâ†“ text inside the IFVG box.")

// --- Quick Panel wiring for FVGs
bool eff_fvg      = qp_fvg
bool eff_fvg_up   = qp_fvg and qp_fvg_up
bool eff_fvg_dn   = qp_fvg and qp_fvg_dn
bool eff_fvg_ce   = qp_fvg and qp_fvg_ce

// --- helpers
toSize(sz) => sz=="tiny"?size.tiny:sz=="small"?size.small:sz=="large"?size.large:sz=="huge"?size.huge:size.normal

// Round a value to the nearest 0.5 (half-point) for display when using "Points".
f_roundHalf(v) =>
    math.round(v * 2.0) / 2.0

// [CHANGE A â€” type FVG extended with 3 IFVG fields]
type FVG
    box   b
    label l
    bool  isUp
    float top
    float bot
    int   x0
    int   x1
    line  ce            // optional CE/midline
    bool  inverted      = false   // true once the FVG is fully closed through â†’ becomes IFVG
    int   invertBar     = na      // bar_index when inversion was confirmed
    bool  ifvgConfirmed = false   // reserved for FASE 2 return-to-zone signal

// [CHANGE B â€” parallel array for IFVG objects + signal state vars]
var FVG[] fvgs  = array.new<FVG>()
var FVG[] ifvgs = array.new<FVG>()

// IFVG signal state â€” reset each bar, set on inversion bar, consumed by future signal module
var bool   bullIfvgConfirmed   = false
var bool   bearIfvgConfirmed   = false
var float  activeIfvgTop       = na
var float  activeIfvgBot       = na
var string activeIfvgDirection = na

// gap detection (3-candle displacement)
isUpGap   = high[3] < low[1]
isDownGap = low[3]  > high[1]

gapPtsUp   = low[1]  - high[3]   // positive
gapPtsDown = low[3]  - high[1]   // positive

// Convert a raw price gap (v) to the selected units.
// - Ticks  = v / syminfo.mintick
// - Points = raw price distance (no extra scaling) â€” this fixes MNQ behavior
f_toUnits(v) =>
    sizeUnits == "Ticks" ? (v / syminfo.mintick) : v

// Format the size for label text. Accepts RAW price distance (in price units).
// Points  : round to nearest 0.5 when fvgRound = true, else show one decimal.
// Ticks   : round to nearest whole tick when fvgRound = true, else one decimal.
f_fmt(v) =>
    if sizeUnits == "Ticks"
        _ticks = v / syminfo.mintick
        if fvgRound
            _rt = math.round(_ticks)
            str.tostring(_rt)
        else
            str.tostring(_ticks, ".1")
    else
        // Points path (no conversion; v is already a price distance)
        _pts_raw = v
        if fvgRound
            _p = math.round(_pts_raw * 2.0) / 2.0     // snap to 0.5
            // show without trailing .0 when whole
            _whole = math.abs(_p - math.round(_p)) < 1e-9
            _whole ? str.tostring(math.round(_p)) : str.tostring(_p, ".1")
        else
            str.tostring(_pts_raw, ".1")

// Create a new FVG row
// [CHANGE D â€” use named parameters so new fields use their defaults]
f_addFVG(bool isUp, float top, float bot, int x0, int x1, float gap) =>
    col = isUp ? fvgColUp : fvgColDn
    b = box.new(x0, top, x1, bot, xloc=xloc.bar_index, bgcolor=col, border_color=na)
    // label position inside box
    midY = (top + bot) / 2.0
    lx = labelPos=="Left" ? x0 + 1 : labelPos=="Right" ? x1 - 1 : math.round((x0 + x1) / 2.0)
    ltxt = showSize ? f_fmt(gap) : ""
    l = label.new(lx, midY, ltxt, xloc=xloc.bar_index, yloc=yloc.price, textcolor=color.new(color.white, 0), color=na, style=label.style_none, size=toSize(sizeLabelSize))
    // optional CE line
    line ce = na
    if eff_fvg_ce
        ce := line.new(x0, midY, x1, midY, xloc=xloc.bar_index, color=color.new(col, 0), style=line.style_dotted, width=1)
    array.unshift(fvgs, FVG.new(b=b, l=l, isUp=isUp, top=top, bot=bot, x0=x0, x1=x1, ce=ce))

// prune very old FVGs (keep ~300)
f_prune() =>
    while array.size(fvgs) > 300
        f = array.pop(fvgs)
        if not na(f.b)
            box.delete(f.b)
        if not na(f.l)
            label.delete(f.l)

// [CHANGE E â€” new prune function for IFVG array]
// prune old IFVGs (keep max 100)
f_pruneIFVG() =>
    while array.size(ifvgs) > 100
        _f = array.pop(ifvgs)
        if not na(_f.b)
            box.delete(_f.b)
        if not na(_f.l)
            label.delete(_f.l)
        if not na(_f.ce)
            line.delete(_f.ce)

// [CHANGE F â€” cleanup blocks extended to cover ifvgs]
// If master FVG toggle is OFF, remove all existing FVG drawings
if not eff_fvg and array.size(fvgs) > 0
    for i = array.size(fvgs)-1 to 0
        _f = array.get(fvgs, i)
        if not na(_f.b)
            box.delete(_f.b)
        if not na(_f.l)
            label.delete(_f.l)
        if not na(_f.ce)
            line.delete(_f.ce)
        array.remove(fvgs, i)

// When master FVG is OFF also clear any IFVG drawings
if not eff_fvg and array.size(ifvgs) > 0
    for i = array.size(ifvgs) - 1 to 0
        _f = array.get(ifvgs, i)
        if not na(_f.b)
            box.delete(_f.b)
        if not na(_f.l)
            label.delete(_f.l)
        array.remove(ifvgs, i)

// If IFVG toggle specifically disabled while master FVG is still ON, clear IFVG drawings
if eff_fvg and not ifvg_enable and array.size(ifvgs) > 0
    for i = array.size(ifvgs) - 1 to 0
        _f = array.get(ifvgs, i)
        if not na(_f.b)
            box.delete(_f.b)
        if not na(_f.l)
            label.delete(_f.l)
        array.remove(ifvgs, i)

// detect/create
if eff_fvg_up and isUpGap
    gap = gapPtsUp
    // Apply threshold in selected units (no rounding; matches new spec)
    _sz = f_toUnits(gap)
    ok  = _sz >= minSize
    if ok
        x0 = bar_index - 3
        x1 = x0 + fvgOffsetBars
        top = low[1]
        bot = high[3]
        f_addFVG(true, top, bot, x0, x1, gap)

if eff_fvg_dn and isDownGap
    gap = gapPtsDown
    // Apply threshold in selected units (no rounding; matches new spec)
    _sz = f_toUnits(gap)
    ok  = _sz >= minSize
    if ok
        x0 = bar_index - 3
        x1 = x0 + fvgOffsetBars
        top = low[3]
        bot = high[1]
        // For DOWN gap, top/bot are inverted visually (top > bot). Ensure top is the higher value.
        upTop = math.max(top, bot)
        dnBot = math.min(top, bot)
        f_addFVG(false, upTop, dnBot, x0, x1, gap)

// [CHANGE G â€” reset IFVG signal state each bar before the maintenance loop]
bullIfvgConfirmed   := false
bearIfvgConfirmed   := false
activeIfvgTop       := na
activeIfvgBot       := na
activeIfvgDirection := na

// maintain: extend right & delete on mitigation / IFVG inversion
sz = array.size(fvgs)
// If CE was turned OFF, hide existing CE lines
if sz > 0 and not eff_fvg_ce
    for j = sz - 1 to 0
        _f = array.get(fvgs, j)
        if not na(_f.ce)
            line.delete(_f.ce)
if sz > 0
    for i = sz - 1 to 0
        f = array.get(fvgs, i)
        // move right edge to keep the same bar-length (offset based from creation x0)
        // Guard against Pine's x-distance limit when updating a bar_index-based box.
        // Only update the right edge if the target index is within ~500 bars of the current bar.
        _targetRight = f.x0 + fvgOffsetBars
        if math.abs(bar_index - _targetRight) <= 500
            box.set_right(f.b, _targetRight)
        // keep label horizontally anchored to chosen position
        lx = labelPos=="Left" ? f.x0 + 1 : labelPos=="Right" ? f.x0 + fvgOffsetBars - 1 : math.round((f.x0 + (f.x0 + fvgOffsetBars)) / 2.0)
        // Guard against Pine's restriction: don't set_x when the target bar index is far from the current bar.
        // This prevents "Bar index value ... is too far from the current bar index" runtime errors.
        if math.abs(bar_index - lx) <= 500
            label.set_x(f.l, lx)
        // vertical center re-evaluated from current box
        curTop = box.get_top(f.b)
        curBot = box.get_bottom(f.b)
        if not na(curTop) and not na(curBot)
            midY_now = (curTop + curBot) / 2.0
            label.set_y(f.l, midY_now)
            if showSize and not na(curTop) and not na(curBot)
                label.set_text(f.l, f_fmt(curTop - curBot))
            if eff_fvg_ce and not na(f.ce)
                // update CE line right edge and y
                _ceRight = f.x0 + fvgOffsetBars
                if math.abs(bar_index - _ceRight) <= 500
                    line.set_x2(f.ce, _ceRight)
                line.set_y1(f.ce, midY_now)
                line.set_y2(f.ce, midY_now)
        else
            // if box became invalid, skip label/line moves
            na

        // [CHANGE H â€” replace mitigation block with IFVG inversion logic]
        // IFVG path: inversion requires a full close through the zone (body confirmation)
        // Standard path: falls back to existing mitType logic when IFVG is disabled
        if ifvg_enable
            // IFVG requires sweep context â€” no standalone inversions allowed
            _sweepWindowValid = not na(sweepBarIndex) and (bar_index - sweepBarIndex <= sweepMaxBarsToIFVG)
            _fvgLinkedToSweep = not na(sweepBarIndex) and f.x0 >= (sweepBarIndex - sweepFvgLookbackBars)
            // Bullish FVG â†’ Bearish IFVG: sweep high must be active + body closes below f.bot
            // Bearish FVG â†’ Bullish IFVG: sweep low must be active + body closes above f.top
            _invertBear = sweepHighActive and _sweepWindowValid and _fvgLinkedToSweep and f.isUp and close < f.bot and barstate.isconfirmed
            _invertBull = sweepLowActive  and _sweepWindowValid and _fvgLinkedToSweep and not f.isUp and close > f.top and barstate.isconfirmed
            if _invertBear or _invertBull
                f.inverted  := true
                f.invertBar := bar_index
                _ifvgCol = f.isUp ? ifvgColBear : ifvgColBull
                _ifvgTxt = ifvgShowLabels ? (f.isUp ? "IFVGâ†“" : "IFVGâ†‘") : ""
                box.set_bgcolor(f.b, _ifvgCol)
                box.set_border_color(f.b, color.new(_ifvgCol, 0))
                label.set_text(f.l, _ifvgTxt)
                label.set_textcolor(f.l, color.white)
                if not na(f.ce)
                    line.delete(f.ce)
                    f.ce := na
                // Set signal state vars on the inversion bar
                if _invertBear
                    bearIfvgConfirmed   := true
                    activeIfvgTop       := f.top
                    activeIfvgBot       := f.bot
                    activeIfvgDirection := "BEAR"
                    sweepHighActive     := false  // consume sweep context â€” one IFVG per sweep
                if _invertBull
                    bullIfvgConfirmed   := true
                    activeIfvgTop       := f.top
                    activeIfvgBot       := f.bot
                    activeIfvgDirection := "BULL"
                    sweepLowActive      := false  // consume sweep context â€” one IFVG per sweep
                array.unshift(ifvgs, f)
                array.remove(fvgs, i)
        else
            // Standard mitigation when IFVG engine is OFF
            useClose = mitType=="Close"
            hit = f.isUp ? (useClose ? close <= curBot : low <= curBot)
                         : (useClose ? close >= curTop : high >= curTop)
            if hit
                box.delete(f.b)
                label.delete(f.l)
                if not na(f.ce)
                    line.delete(f.ce)
                array.remove(fvgs, i)

f_prune()

// ===== 4.1) IFVG Engine â€” maintenance loop =====
// Extends IFVG boxes to the right and prunes by age.
if ifvg_enable and array.size(ifvgs) > 0
    for i = array.size(ifvgs) - 1 to 0
        _f = array.get(ifvgs, i)
        // Prune by age: count bars since inversion
        if not na(_f.invertBar) and (bar_index - _f.invertBar) > ifvgMaxAge
            if not na(_f.b)
                box.delete(_f.b)
            if not na(_f.l)
                label.delete(_f.l)
            array.remove(ifvgs, i)
            continue
        // Extend box right edge to current bar (guard: left edge must be within 500 bars)
        if not na(_f.b) and (bar_index - _f.x0) <= 500
            box.set_right(_f.b, bar_index)

f_pruneIFVG()

// Expire sweep context when the IFVG window closes without a confirmed IFVG
if not na(sweepBarIndex) and (bar_index - sweepBarIndex > sweepMaxBarsToIFVG)
    sweepHighActive := false
    sweepLowActive  := false
    sweepBarIndex   := na

// --- Force-refresh FVG label texts when display options change (safe for far-away boxes)
var string _fvg_lastUnits = sizeUnits
var bool   _fvg_lastRound = fvgRound

f_refreshFvgTexts() =>
    for i = 0 to array.size(fvgs) - 1
        _f = array.get(fvgs, i)
        if not na(_f) and not na(_f.b) and not na(_f.l)
            _t = box.get_top(_f.b)
            _b = box.get_bottom(_f.b)
            if not na(_t) and not na(_b)
                // Only update text; do not move x/y to avoid "bar index too far" errors
                label.set_text(_f.l, showSize ? f_fmt(_t - _b) : "")

// Trigger a refresh if the user switches Points/Ticks or toggles rounding
if (sizeUnits != _fvg_lastUnits) or (fvgRound != _fvg_lastRound)
    f_refreshFvgTexts()
    _fvg_lastUnits := sizeUnits
    _fvg_lastRound := fvgRound

// =========================
// 5) CHECKLIST (20 rows) â€” shown via Quick Panel toggle
// =========================
if qp_checklist
    // Header & content groups
    var string GP1 = 'Checklist â€” Header'
    var string GP2 = 'Checklist â€” Rows'

    // Header inputs
    cl_pos_str   = input.string('Top Right', 'Position', options=[         'Top Left','Top Center','Top Right','Middle Left','Middle Center','Middle Right','Bottom Left','Bottom Center','Bottom Right'    ], group=GP1)
    cl_pos = cl_pos_str=='Top Left'?position.top_left:
             cl_pos_str=='Top Center'?position.top_center:
             cl_pos_str=='Top Right'?position.top_right:
             cl_pos_str=='Middle Left'?position.middle_left:
             cl_pos_str=='Middle Center'?position.middle_center:
             cl_pos_str=='Middle Right'?position.middle_right:
             cl_pos_str=='Bottom Left'?position.bottom_left:
             cl_pos_str=='Bottom Center'?position.bottom_center:position.bottom_right

    cl_header    = input.string('Checklist', 'Header', group=GP1)
    cl_hdr_txt   = input.color(color.white, 'Header Text', group=GP1)
    cl_hdr_bg    = input.color(color.new(color.blue, 20), 'Header Background', group=GP1)
    cl_frame_col = input.color(color.new(color.white, 0), 'Frame Color', group=GP1)
    cl_size_str  = input.string('Normal', 'Text Size', options=['Tiny','Small','Normal','Large','Huge'], group=GP1)
    cl_size      = cl_size_str=='Tiny'?size.tiny:cl_size_str=='Small'?size.small:cl_size_str=='Large'?size.large:cl_size_str=='Huge'?size.huge:size.normal

    cl_txt_col   = input.color(color.new(color.white, 0), 'Row Text', group=GP2)
    cl_bg_col    = input.color(color.new(color.black, 70), 'Row Background', group=GP2)
    cl_rows      = input.int(8, 'Number of Visible Rows', minval=1, maxval=20, group=GP2)
    cl_score     = input.bool(true, 'Show Trade Score %', group=GP2)

    // 20 rows (bool + text)
    cl1  = input.bool(true, 'Row 1', group=GP2),  tx1  = input.string('Custom Day Range', 'T1', group=GP2)
    cl2  = input.bool(true, 'Row 2', group=GP2),  tx2  = input.string('PDH/PDL Rays',      'T2', group=GP2)
    cl3  = input.bool(true, 'Row 3', group=GP2),  tx3  = input.string('ICT Killzones',     'T3', group=GP2)
    cl4  = input.bool(true, 'Row 4', group=GP2),  tx4  = input.string('KZ Midpoint',       'T4', group=GP2)
    cl5  = input.bool(true, 'Row 5', group=GP2),  tx5  = input.string('KZ Pivot Labels',   'T5', group=GP2)
    cl6  = input.bool(true, 'Row 6', group=GP2),  tx6  = input.string('Equal Highs',       'T6', group=GP2)
    cl7  = input.bool(true, 'Row 7', group=GP2),  tx7  = input.string('Equal Lows',        'T7', group=GP2)
    cl8  = input.bool(true, 'Row 8', group=GP2),  tx8  = input.string('FVG Up',            'T8', group=GP2)
    cl9  = input.bool(true, 'Row 9', group=GP2),  tx9  = input.string('FVG Down',          'T9', group=GP2)
    cl10 = input.bool(true, 'Row 10', group=GP2), tx10 = input.string('FVG CE',            'T10', group=GP2)
    cl11 = input.bool(true, 'Row 11', group=GP2), tx11 = input.string('NY 9:30 Marker',    'T11', group=GP2)
    cl12 = input.bool(true, 'Row 12', group=GP2), tx12 = input.string('NY 11:00 Marker',   'T12', group=GP2)
    cl13 = input.bool(true, 'Row 13', group=GP2), tx13 = input.string('Use Bodies (FVG)',  'T13', group=GP2)
    cl14 = input.bool(true, 'Row 14', group=GP2), tx14 = input.string('CE vs Full Fill',   'T14', group=GP2)
    cl15 = input.bool(true, 'Row 15', group=GP2), tx15 = input.string('Extend Until Mit.', 'T15', group=GP2)
    cl16 = input.bool(true, 'Row 16', group=GP2), tx16 = input.string('Stop Mid on Mit.',  'T16', group=GP2)
    cl17 = input.bool(true, 'Row 17', group=GP2), tx17 = input.string('EQ Label Text',     'T17', group=GP2)
    cl18 = input.bool(true, 'Row 18', group=GP2), tx18 = input.string('EQ Extend Right',   'T18', group=GP2)
    cl19 = input.bool(true, 'Row 19', group=GP2), tx19 = input.string('Checklist Pinned',  'T19', group=GP2)
    cl20 = input.bool(true, 'Row 20', group=GP2), tx20 = input.string('Timer Active',      'T20', group=GP2)

    var table clTable = table.new(cl_pos, 2, 24, border_width=2, border_color=cl_frame_col, frame_width=2, frame_color=cl_frame_col)

    // Compute score
    _checked = 0
    for ii = 1 to cl_rows
        _on = ii==1?cl1:ii==2?cl2:ii==3?cl3:ii==4?cl4:ii==5?cl5:ii==6?cl6:ii==7?cl7:ii==8?cl8:ii==9?cl9:ii==10?cl10:ii==11?cl11:ii==12?cl12:ii==13?cl13:ii==14?cl14:ii==15?cl15:ii==16?cl16:ii==17?cl17:ii==18?cl18:ii==19?cl19:cl20
        if _on
            _checked += 1
    _score = cl_rows > 0 ? math.round((_checked / cl_rows) * 100) : 0
    _score_col = _score >= 75 ? color.lime : _score >= 50 ? color.yellow : color.red

    if barstate.islast
        table.clear(clTable, 0, 0, 1, 23)
        // header
        table.cell(clTable, 0, 0, ' '+cl_header+' ', text_size=cl_size, text_color=cl_hdr_txt, bgcolor=cl_hdr_bg)
        table.merge_cells(clTable, 0, 0, 1, 0)
        // rows
        for ii = 1 to cl_rows
            _on = ii==1?cl1:ii==2?cl2:ii==3?cl3:ii==4?cl4:ii==5?cl5:ii==6?cl6:ii==7?cl7:ii==8?cl8:ii==9?cl9:ii==10?cl10:ii==11?cl11:ii==12?cl12:ii==13?cl13:ii==14?cl14:ii==15?cl15:ii==16?cl16:ii==17?cl17:ii==18?cl18:ii==19?cl19:cl20
            _tx = ii==1?tx1:ii==2?tx2:ii==3?tx3:ii==4?tx4:ii==5?tx5:ii==6?tx6:ii==7?tx7:ii==8?tx8:ii==9?tx9:ii==10?tx10:ii==11?tx11:ii==12?tx12:ii==13?tx13:ii==14?tx14:ii==15?tx15:ii==16?tx16:ii==17?tx17:ii==18?tx18:ii==19?tx19:tx20
            table.cell(clTable, 0, ii, _on ? 'âœ”' : 'âœ˜', text_size=cl_size, text_color=_on?color.lime:#FF4500, bgcolor=cl_bg_col)
            table.cell(clTable, 1, ii, _tx, text_size=cl_size, text_color=cl_txt_col, bgcolor=cl_bg_col)
        if cl_score
            table.cell(clTable, 0, cl_rows+1, 'Score', text_size=cl_size, text_color=#FFD700, bgcolor=cl_bg_col)
            table.cell(clTable, 1, cl_rows+1, str.tostring(_score)+'%', text_size=cl_size, text_color=_score_col, bgcolor=cl_bg_col)

// =========================
// 6) TIMER (bottom-center countdown) â€” shown via Quick Panel toggle
// =========================
if qp_timer
    grpTM = 'Timer'
    tm_pos_str   = input.string('Bottom Center', 'Position', options=[         'Top Left','Top Center','Top Right','Middle Left','Middle Center','Middle Right','Bottom Left','Bottom Center','Bottom Right'    ], group=grpTM)
    tm_pos = tm_pos_str=='Top Left'?position.top_left:
             tm_pos_str=='Top Center'?position.top_center:
             tm_pos_str=='Top Right'?position.top_right:
             tm_pos_str=='Middle Left'?position.middle_left:
             tm_pos_str=='Middle Center'?position.middle_center:
             tm_pos_str=='Middle Right'?position.middle_right:
             tm_pos_str=='Bottom Left'?position.bottom_left:
             tm_pos_str=='Bottom Center'?position.bottom_center:position.bottom_right

    tm_size_str  = input.string('Large', 'Text Size', options=['Tiny','Small','Normal','Large','Huge'], group=grpTM)
    tm_size      = tm_size_str=='Tiny'?size.tiny:tm_size_str=='Small'?size.small:tm_size_str=='Large'?size.large:tm_size_str=='Huge'?size.huge:size.normal
    tm_txt_col   = input.color(color.white, 'Text Color', group=grpTM)
    tm_bg_col    = input.color(color.new(color.black, 85), 'Background', group=grpTM)
    tm_alert_col = input.color(color.new(color.red, 0), 'Alert Text Color', group=grpTM)
    tm_show_bg   = input.bool(true, 'Show Background', group=grpTM)
    tm_alert_sec = input.int(5, 'Alert at last N seconds', minval=1, maxval=30, group=grpTM)

    // timer table
    var table tmTable = table.new(tm_pos, 1, 1)

    // Compute remaining time for current bar
    tf_ms  = timeframe.in_seconds(timeframe.period) * 1000
    t_close = time + tf_ms
    rem_ms  = math.max(0, t_close - timenow)
    rem_s   = math.floor(rem_ms / 1000)

    // blinking when in alert window
    blink = rem_s <= tm_alert_sec and (math.floor((timenow/1000) % 2) == 0)
    txt_col = blink ? tm_alert_col : tm_txt_col
    bg_col  = tm_show_bg ? tm_bg_col : na

    // format mm:ss
    mm = math.floor(rem_s / 60)
    ss = rem_s % 60
    txt = str.format('{0}:{1}', str.tostring(mm), str.tostring(ss, '00'))

    if barstate.islast
        table.clear(tmTable, 0, 0, 0, 0)
        table.cell(tmTable, 0, 0, txt, text_size=tm_size, text_color=txt_col, bgcolor=bg_col)

// ===== 8) PLS SIGNALS =====
grpSignals = "Signals"
showSignals = input.bool(true, "Show Signals", group=grpSignals, tooltip="Show BUY/SELL labels on the chart when an IFVG is confirmed.")

buySignal  = bullIfvgConfirmed
sellSignal = bearIfvgConfirmed

if showSignals and buySignal
    label.new(bar_index, low, "BUY",
        style=label.style_label_up,
        color=color.green,
        textcolor=color.white,
        size=size.normal)

if showSignals and sellSignal
    label.new(bar_index, high, "SELL",
        style=label.style_label_down,
        color=color.red,
        textcolor=color.white,
        size=size.normal)

alertcondition(buySignal,  "PLS BUY",  "BUY â€” IFVG confirmado")
alertcondition(sellSignal, "PLS SELL", "SELL â€” IFVG confirmado")


