## UI Configuration

```typescript
/**
 * Configuration for customizing the UI.
 */
export type UiConfig = {
    /**
     * Configuration for customizable labels displayed in the UI.
     * Labels can include placeholders resolved from the Conversation object where placeholder value
     * corresponds to a field in Conversation object. Refer to the documentation for more details on
     * placeholders.
     */
    labels?: UiLabelsConfig;
    
    /**
     * Configuration for controlling the visibility or size of specific UI components.
     */
    layout?: UiLayoutConfig;
    
    /**
     * Configuration for customizing the application's appearance using custom CSS properties.
     */
    theme?: UiThemeConfig;
};
```

### Labels configuration

![Labels configuration](https://github.com/infobip/infobip-inbox/blob/main/assets/Inbox_Labels.svg)

```typescript
/**
 * Configuration for customizable labels displayed in the UI.
 *
 * **Expressions:**
 * You can use strings containing placeholders to dynamically display values from the `conversation` object.
 * Placeholders are defined using curly braces `{}` and the name of the field to be inserted.
 *
 * For example:
 * If you want to display the sender's number in the list item title, you could use the following
 * expression:
 *
 * @example
 * {
 *   "listItemTitle": "From: {metadata.sender.number}"
 * }
 */
export type UiLabelsConfig = {
    /**
     * The title displayed at the top of the conversation list. Defaults to "Inbox".
     */
    listTitle?: string;
    
    /**
     * Expression or string defining the title of each list item. Defaults to the "topic" field of
     * the conversation.
     */
    listItemTitle?: string;
    
    /**
     * Expression or string defining the subtitle of each list item.
     */
    listItemSubtitle?: string;
    
    /**
     * Expression or string defining the footer of each list item.
     */
    listItemFooter?: string;
    
    /**
     * Expression or string defining the title of the conversation details header.
     */
    detailsHeaderTitle?: string;
    
    /**
     * Expression or string defining the subtitle of the conversation details header.
     */
    detailsHeaderSubtitle?: string;
};
```

### Layout configuration

![Layout configuration](https://github.com/infobip/infobip-inbox/blob/main/assets/Inbox_Layout.svg)

```typescript
/**
 * Configuration for controlling the visibility or size of specific UI components.
 */
export type UiLayoutConfig = {
    /**
     * Whether to hide the create button in the UI. Defaults to `false`.
     */
    hideCreateButton?: boolean;
    
    /**
     * Whether to hide the list header in the conversation list. Defaults to `false`.
     */
    hideListHeader?: boolean;

    /**
     * Whether to hide the unread message count indicator. Defaults to `false`.
     */
    hideUnreadMessageCount?: boolean;
    
    /**
     * Whether to hide the details header in the conversation view. Defaults to `false`.
     */
    hideDetailsHeader?: boolean;
    
    /**
     * Whether to disable the responsive layout mode. Defaults to `false`.
     */
    disableResponsiveMode?: boolean;
    
    /**
     * Specifies the width of the sidebar (e.g., "300px").
     */
    sidebarWidth?: string;
    
    /**
     * Specifies the minimum width of the sidebar (e.g., "200px").
     */
    sidebarMinWidth?: string;
};
```

### Theme configuration

![Theme configuration](https://github.com/infobip/infobip-inbox/blob/main/assets/Inbox_Theme.svg)

```typescript
/**
 * Comprehensive configuration for theming the UI.
 */
export type UiThemeConfig = {
    /** Default styles applied globally to the UI. */
    defaults?: {
        /** Default font family for the UI. */
        fontFamily?: string;

        /** Primary text color for the UI. */
        textColor?: string;

        /** Secondary text color for less prominent content. */
        secondaryTextColor?: string;

        /** Text color for headings. */
        headingsTextColor?: string;

        /** Default border radius for UI elements. */
        borderRadius?: string;

        /** Styles for different status levels (info, warning, error). */
        statuses?: {
            info?: UiStatusStyle;
            warning?: UiStatusStyle;
            error?: UiStatusStyle;
        };

        /** Button style configurations for primary and secondary buttons. */
        buttons?: {
            primary?: UiButtonStyle;
            secondary?: UiButtonStyle;
        };

        /** Input field style configurations. */
        inputs?: UiInputStyle;
    };

    /** Styles for the list sidebar. */
    listSidebar?: {
        /** Background color of the sidebar. */
        backgroundColor?: string;

        /** Padding inside the sidebar. */
        padding?: string;
    };

    /** Style configuration for the list header. */
    listHeader?: UiBaseStyle;

    /** Container styles for the list view. */
    listContainer?: {
        /** Background color of the list container. */
        backgroundColor?: string;

        /** Gap between items in the list container. */
        gap?: string;
    };

    /** Wrapper styles for list items, including margins and padding. */
    listItemWrapper?: UiSpacingStyle;

    /** Style configuration for list items. */
    listItem?: UiBaseStyle & {
        /** Styles applied when a list item is hovered over. */
        hover?: UiInteractionStyle;

        /** Styles applied when a list item is active (selected). */
        active?: UiInteractionStyle;

        /** Styles applied when a list item is focused. */
        focus?: UiInteractionStyle;
    };

    /** Title styles for list items. */
    listItemTitle?: UiTextStyle & UiSpacingStyle;

    /** Subtitle styles for list items. */
    listItemSubtitle?: UiTextStyle & UiSpacingStyle;

    /** Footer styles for list items. */
    listItemFooter?: UiTextStyle & UiSpacingStyle;

    /** Styles for the unread message count indicator. */
    unreadMessageCount?: UiBaseStyle;

    /** Styles for the conversation details header. */
    detailsHeader?: {
        /** Padding inside the details header. */
        padding?: string;

        /** Background color of the details header. */
        backgroundColor?: string;
    };

    /** Title styles for the details header. */
    detailsHeaderTitle?: UiTextStyle & UiSpacingStyle;

    /** Subtitle styles for the details header. */
    detailsHeaderSubtitle?: UiTextStyle & UiSpacingStyle;

    /** Styles for the messages list container. */
    messagesList?: {
        /** Background color of the messages list. */
        backgroundColor?: string;

        /** Padding inside the messages list. */
        padding?: string;
    };

    /** Base styles for message bubbles. */
    messageBubble?: UiBaseStyle;

    /** Styles for user message bubbles. */
    messageBubbleUser?: {
        /** Text color inside the user's message bubble. */
        textColor?: string;

        /** Background color of the user's message bubble. */
        backgroundColor?: string;

        /** Border radius for the user's message bubble. */
        borderRadius?: string;
    };

    /** Styles for agent message bubbles. */
    messageBubbleAgent?: {
        /** Text color inside the agent's message bubble. */
        textColor?: string;

        /** Background color of the agent's message bubble. */
        backgroundColor?: string;

        /** Border radius for the agent's message bubble. */
        borderRadius?: string;
    };
};

/**
 * Defines customizable text styles for UI elements.
 */
export type UiTextStyle = {
    /** Font size of the text (e.g., "14px", "1rem"). */
    fontSize?: string;

    /** Font weight of the text (e.g., "normal", "bold", "500"). */
    fontWeight?: string;

    /** Color of the text (e.g., "#333", "rgba(0,0,0,0.8)"). */
    textColor?: string;

    /** Line height of the text (e.g., "1.5", "20px"). */
    lineHeight?: string;

    /** Letter spacing for the text (e.g., "0.5px"). */
    letterSpacing?: string;

    /** If true, truncates text with an ellipsis when it overflows. */
    applyEllipsis?: boolean;
};

/**
 * Defines customizable styles for buttons, including their states (hover, active, disabled).
 */
export type UiButtonStyle = {
    /** Text color of the button. */
    textColor?: string;

    /** Background color of the button. */
    backgroundColor?: string;

    /** Border color of the button. */
    borderColor?: string;

    /** Styles applied when the button is hovered over. */
    hover?: {
        /** Background color on hover. */
        backgroundColor?: string;

        /** Border color on hover. */
        borderColor?: string;
    };

    /** Styles applied when the button is active (pressed). */
    active?: {
        /** Background color when active. */
        backgroundColor?: string;

        /** Border color when active. */
        borderColor?: string;
    };

    /** Styles applied when the button is disabled. */
    disabled?: {
        /** Text color when disabled. */
        textColor?: string;

        /** Background color when disabled. */
        backgroundColor?: string;

        /** Border color when disabled. */
        borderColor?: string;
    };
};

/**
 * Defines customizable styles for status indicators (info, warning, error).
 */
export type UiStatusStyle = {
    /** Text color for the status. */
    textColor?: string;

    /** Background color for the status. */
    backgroundColor?: string;

    /** Border color for the status. */
    borderColor?: string;
};

/**
 * Defines margin and padding styles for spacing.
 */
export type UiSpacingStyle = {
    /** Margin applied to the element (e.g., "10px", "1rem"). */
    margin?: string;

    /** Padding applied to the element (e.g., "10px", "1rem"). */
    padding?: string;
};

/**
 * Base style configuration for UI elements, including spacing, typography, and borders.
 */
export type UiBaseStyle = UiSpacingStyle & {
    /** Font size of the element's text. */
    fontSize?: string;

    /** Font weight of the element's text. */
    fontWeight?: string;

    /** Text color of the element. */
    textColor?: string;

    /** Line height of the element's text. */
    lineHeight?: string;

    /** Letter spacing of the element's text. */
    letterSpacing?: string;

    /** Background color of the element. */
    backgroundColor?: string;

    /** Border color of the element. */
    borderColor?: string;

    /** Border radius applied to the element (e.g., "5px", "50%"). */
    borderRadius?: string;

    /** Border shorthand (e.g., "1px solid #000"). */
    border?: string;

    /** Box shadow applied to the element. */
    boxShadow?: string;
};

/**
 * Customizable style configuration for input fields.
 */
export type UiInputStyle = UiBaseStyle & {
    /** Styles for the input's placeholder text. */
    placeholder?: {
        /** Text color of the placeholder. */
        textColor?: string;
    };

    /** Styles applied when the input is focused. */
    focus?: {
        /** Border color when focused. */
        borderColor?: string;
    };

    /** Styles applied when the input is disabled. */
    disabled?: {
        /** Background color when disabled. */
        backgroundColor?: string;

        /** Text color when disabled. */
        textColor?: string;

        /** Border color when disabled. */
        borderColor?: string;
    };
};

/**
 * Defines styles for interactive UI states (hover, active, focus).
 */
export type UiInteractionStyle = {
    /** Font weight for the interactive state. */
    fontWeight?: string;

    /** Background color for the interactive state. */
    backgroundColor?: string;

    /** Border shorthand for the interactive state. */
    border?: string;

    /** Border color for the interactive state. */
    borderColor?: string;

    /** Box shadow applied in the interactive state. */
    boxShadow?: string;
};
```
