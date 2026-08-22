# UI Architecture for MarinaAI on Linux GNOME Desktop

## Introduction

This document outlines the UI architecture for MarinaAI on Linux GNOME Desktop, covering the design and implementation of two primary surfaces: a non-intrusive ambient floating HUD/pill and an on-demand interactive companion window. We will also delve into the D-Bus UI and overlay contract, providing a comprehensive specification and code templates for a production-grade implementation.

## Surface 1: Non-Intrusive Ambient Floating HUD/Pill

### Requirements

* Appear during active voice interactions (listening waveform, live transcription pill, speech volume visualizer)
* Never steal window focus or block user typing
* Click-through input pass-through while active, with smooth auto-fade

### Technical Evaluation

We will evaluate two approaches for implementing the floating HUD/pill:

1. **GNOME Shell Extension In-Process Actor (Gjs/St/Clutter)**
	* Pros: Tight integration with GNOME Shell, easy access to shell APIs
	* Cons: Limited control over rendering and input handling
2. **Out-of-Process GTK4 Layer Shell (gtk4-layer-shell)**
	* Pros: Fine-grained control over rendering and input handling, better performance
	* Cons: Requires more complex implementation, additional dependencies

Based on the requirements, we recommend using the Out-of-Process GTK4 Layer Shell approach, as it provides better control over rendering and input handling, which is crucial for a non-intrusive and click-through HUD/pill.

### Implementation

We will create a GTK4 application using the `gtk4-layer-shell` library to render the floating HUD/pill. The application will use the `LayerShell` protocol to manage the window's visibility, position, and input handling.

**Code Template (HUD/Pill Application)**
```c
// hud-pill.c
#include <gtk/gtk.h>
#include <layer-shell/layer-shell.h>

#define HUD_PILL_WIDTH 200
#define HUD_PILL_HEIGHT 50

struct HudPill {
    GtkApplication *app;
    GtkWindow *window;
    LayerShell *layer_shell;
};

static void hud_pill_init(HudPill *self) {
    self->app = gtk_application_new("org.marina.hud-pill", G_APPLICATION_FLAGS_NONE);
    self->window = gtk_window_new(GTK_WINDOW_TOPLEVEL);
    self->layer_shell = layer_shell_new(self->window);
}

static void hud_pill_show(HudPill *self) {
    gtk_widget_show_all(GTK_WIDGET(self->window));
    layer_shell_set_anchor(self->layer_shell, LAYER_SHELL_EDGE_CENTER);
    layer_shell_set_size(self->layer_shell, HUD_PILL_WIDTH, HUD_PILL_HEIGHT);
}

static void hud_pill_hide(HudPill *self) {
    gtk_widget_hide(GTK_WIDGET(self->window));
}

int main(int argc, char *argv[]) {
    HudPill hud_pill;
    hud_pill_init(&hud_pill);

    // Connect to D-Bus and listen for voice interaction events
    //...

    // Show/hide HUD/pill based on voice interaction events
    //...

    return 0;
}
```

## Surface 2: On-Demand Interactive Companion Window (Marina Hub/Settings)

### Requirements

* Summoned via hotkey (Super+Alt+M), top-bar click, or voice
* Libadwaita/GTK4 layout (AdwNavigationView, AdwPreferencesPage) for reading full responses, copying code blocks, reviewing EvidenceGraph DAGs, managing skills & MCP servers, and configuring models

### Implementation

We will create a Libadwaita application using the `AdwNavigationView` and `AdwPreferencesPage` widgets to render the companion window.

**Code Template (Companion Window Application)**
```c
// companion-window.c
#include <adwaita.h>
#include <gtk/gtk.h>

#define COMPANION_WINDOW_WIDTH 800
#define COMPANION_WINDOW_HEIGHT 600

struct CompanionWindow {
    AdwApplication *app;
    AdwWindow *window;
    AdwNavigationView *nav_view;
    AdwPreferencesPage *prefs_page;
};

static void companion_window_init(CompanionWindow *self) {
    self->app = adw_application_new("org.marina.companion-window", ADW_APPLICATION_FLAGS_NONE);
    self->window = adw_window_new(self->app);
    self->nav_view = adw_navigation_view_new();
    self->prefs_page = adw_preferences_page_new();
}

static void companion_window_show(CompanionWindow *self) {
    gtk_widget_show_all(GTK_WIDGET(self->window));
    adw_window_set_content(self->window, self->nav_view);
}

static void companion_window_hide(CompanionWindow *self) {
    gtk_widget_hide(GTK_WIDGET(self->window));
}

int main(int argc, char *argv[]) {
    CompanionWindow companion_window;
    companion_window_init(&companion_window);

    // Connect to D-Bus and listen for hotkey/voice events
    //...

    // Show/hide companion window based on hotkey/voice events
    //...

    return 0;
}
```

## D-Bus UI and Overlay Contract

### Interface Definition

We will define three D-Bus interfaces:

1. **org.marina.UI**: For interacting with the HUD/pill and companion window
	* Methods:
		+ `ShowHudPill`: Show the HUD/pill
		+ `HideHudPill`: Hide the HUD/pill
		+ `ShowCompanionWindow`: Show the companion window
		+ `HideCompanionWindow`: Hide the companion window
2. **org.marina.Overlay**: For managing the overlay (e.g., positioning, sizing)
	* Methods:
		+ `SetAnchor`: Set the anchor point for the overlay
		+ `SetSize`: Set the size of the overlay
3. **org.marina.Hub**: For interacting with the Marina Hub (e.g., reading responses, managing skills)
	* Methods:
		+ `GetResponse`: Get a response from the Marina Hub
		+ `ManageSkills`: Manage skills and MCP servers

### Implementation

We will implement the D-Bus interfaces using the `GDBus` library.

**Code Template (D-Bus Interface Implementation)**
```c
// dbus-interfaces.c
#include <gdbus.h>

#define MARINA_DBUS_SERVICE "org.marina"
#define MARINA_DBUS_OBJECT_PATH "/org/marina"

static GDBusNodeInfo *node_info;

static gboolean marina_dbus_handle_method_call(GDBusConnection *connection,
                                             const gchar *sender,
                                             const gchar *object_path,
                                             const gchar *interface_name,
                                             const gchar *method_name,
                                             GVariant *parameters,
                                             GDBusMethodInvocation *invocation,
                                             gpointer user_data) {
    // Handle method calls for org.marina.UI, org.marina.Overlay, and org.marina.Hub
    //...
}

int main(int argc, char *argv[]) {
    // Create the D-Bus node info
    node_info = g_dbus_node_info_new_for_xml(MARINA_DBUS_SERVICE, MARINA_DBUS_OBJECT_PATH);

    // Register the D-Bus interfaces
    g_dbus_connection_register_object(g_dbus_connection_new_for_bus(G_BUS_TYPE_SESSION, MARINA_DBUS_SERVICE, MARINA_DBUS_OBJECT_PATH));

    return 0;
}
```

## Concrete Implementation Code

### GNOME Shell Extension

We will create a GNOME Shell extension to integrate the HUD/pill and companion window with the GNOME Shell.

**Code Template (GNOME Shell Extension)**
```javascript
// extension.js
const { St, Clutter, GObject, Gtk } = imports.gi;

class MarinaExtension {
    constructor() {
        this._hudPill = null;
        this._companionWindow = null;
    }

    enable() {
        // Create the HUD/pill and companion window
        this._hudPill = new HudPill();
        this._companionWindow = new CompanionWindow();

        // Connect to D-Bus and listen for voice interaction events
        //...
    }

    disable() {
        // Destroy the HUD/pill and companion window
        this._hudPill.destroy();
        this._companionWindow.destroy();
    }
}

function init() {
    return new MarinaExtension();
}
```

### Libadwaita Companion Window Blueprint

We will create a Libadwaita blueprint for the companion window.

**Code Template (Libadwaita Companion Window Blueprint)**
```xml
<!-- companion-window.ui -->
<interface>
    <template class="AdwWindow" id="companion-window">
        <property name="title">Marina Companion Window</property>
        <property name="default-width">800</property>
        <property name="default-height">600</property>
        <child>
            <object class="AdwNavigationView" id="nav-view">
                <property name="hexpand">true</property>
                <property name="vexpand">true</property>
            </object>
        </child>
        <child>
            <object class="AdwPreferencesPage" id="prefs-page">
                <property name="hexpand">true</property>
                <property name="vexpand">true</property>
            </object>
        </child>
    </template>
</interface>
```

### Input Pass-Through Mechanics

We will implement input pass-through mechanics to allow the HUD/pill to receive input events without stealing window focus.

**Code Template (Input Pass-Through Mechanics)**
```c
// input-pass-through.c
#include <X11/Xlib.h>
#include <X11/Xutil.h>

#define INPUT_PASS_THROUGH_MASK (ButtonPressMask | ButtonReleaseMask | KeyPressMask | KeyReleaseMask)

void input_pass_through_init(Display *display, Window window) {
    XSelectInput(display, window, INPUT_PASS_THROUGH_MASK);
}

void input_pass_through_handle_event(Display *display, XEvent *event) {
    // Handle input events and pass them through to the underlying window
    //...
}
```

Note that this is a high-level overview of the UI architecture and implementation details. You may need to modify and extend this code to fit your specific requirements. Additionally, this code is for illustrative purposes only and may not be suitable for production use without further testing and refinement.